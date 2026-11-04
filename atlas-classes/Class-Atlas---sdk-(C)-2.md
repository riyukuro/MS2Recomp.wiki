# SDK / third-party (RTTI only) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - sdk](Class-Atlas---sdk) · 141 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>>

**class** · size 0x198 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>>`, `CryptoPP::DL_SignerBase<class CryptoPP::Integer>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>`, `CryptoPP::PK_Signer`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PrivateKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312f780` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>>` · TD `0x143aa8830` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1, int>, struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>`<br>`>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1, int>, struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>`<br>`>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::DL_SS<`<br>`struct CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1, int>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Signer, class`<br>`CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Signer` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312f780` · subobject +0x0 · 19 slots

COL `0x1432dd1a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374ef0` | `FUN_142374ef0` | - |
| 1 | `0x142349560` | `FUN_142349560` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x1423413c0` | `FUN_1423413c0` | - |
| 4 | `0x1423415b0` | `FUN_1423415b0` | - |
| 5 | `0x1423403d0` | `FUN_1423403d0` | - |
| 6 | `0x14232f170` | `FUN_14232f170` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345c10` | `FUN_142345c10` | - |
| 9 | `0x1423787a0` | `FUN_1423787a0` | - |
| 10 | `0x14233fdf0` | `FUN_14233fdf0` | - |
| 11 | `0x142307740` | `FUN_142307740` | - |
| 12 | `0x142349010` | `FUN_142349010` | - |
| 13 | `0x142307790` | `FUN_142307790` | - |
| 14 | `0x142307820` | `FUN_142307820` | - |
| 15 | `0x1423780f0` | `FUN_1423780f0` | - |
| 16 | `0x142378070` | `FUN_142378070` | - |
| 17 | `0x142377e40` | `FUN_142377e40` | - |
| 18 | `0x142377e00` | `FUN_142377e00` | - |

### Vftable `0x14312f820` · subobject +0x8 · 7 slots

COL `0x1432dd468` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423749bc` | `FUN_1423749bc` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x1423752d0` | `FUN_1423752d0` | - |
| 3 | `0x14232d6d0` | `FUN_14232d6d0` | - |
| 4 | `0x14233a350` | `FUN_14233a350` | - |
| 5 | `0x142375200` | `FUN_142375200` | - |
| 6 | `0x14233a990` | `FUN_14233a990` | - |

### Vftable `0x14312f860` · subobject +0x10 · 2 slots

COL `0x1432dd490` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423751b0` | `FUN_1423751b0` | - |
| 1 | `0x142377ee0` | `FUN_142377ee0` | - |

## CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>>

**class** · size 0x198 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>>`, `CryptoPP::DL_SignerBase<class CryptoPP::Integer>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>`, `CryptoPP::PK_Signer`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PrivateKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312f980` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>>` · TD `0x143aa9440` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1, int>, struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>`<br>`>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1, int>, struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>`<br>`>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::DL_SS<`<br>`struct CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1, int>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Signer, class`<br>`CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Signer` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312f980` · subobject +0x0 · 19 slots

COL `0x1432dda08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374f70` | `FUN_142374f70` | - |
| 1 | `0x142349560` | `FUN_142349560` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x1423413c0` | `FUN_1423413c0` | - |
| 4 | `0x1423415b0` | `FUN_1423415b0` | - |
| 5 | `0x1423403d0` | `FUN_1423403d0` | - |
| 6 | `0x14232f170` | `FUN_14232f170` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345c10` | `FUN_142345c10` | - |
| 9 | `0x1423787e0` | `FUN_1423787e0` | - |
| 10 | `0x14233fdf0` | `FUN_14233fdf0` | - |
| 11 | `0x142307740` | `FUN_142307740` | - |
| 12 | `0x142349010` | `FUN_142349010` | - |
| 13 | `0x142307790` | `FUN_142307790` | - |
| 14 | `0x142307820` | `FUN_142307820` | - |
| 15 | `0x142378100` | `FUN_142378100` | - |
| 16 | `0x142378080` | `FUN_142378080` | - |
| 17 | `0x142377e50` | `FUN_142377e50` | - |
| 18 | `0x142377e10` | `FUN_142377e10` | - |

### Vftable `0x14312fa20` · subobject +0x8 · 7 slots

COL `0x1432ddcd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423749c8` | `FUN_1423749c8` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x1423752f0` | `FUN_1423752f0` | - |
| 3 | `0x14232d6d0` | `FUN_14232d6d0` | - |
| 4 | `0x14233a350` | `FUN_14233a350` | - |
| 5 | `0x142375210` | `FUN_142375210` | - |
| 6 | `0x14233a990` | `FUN_14233a990` | - |

### Vftable `0x14312fa60` · subobject +0x10 · 2 slots

COL `0x1432ddd00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423751c0` | `FUN_1423751c0` | - |
| 1 | `0x142377ef0` | `FUN_142377ef0` | - |

## CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>>

**class** · size 0x198 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>, class CryptoPP::DSA2<class CryptoPP::SHA1>>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>, class CryptoPP::DSA2<class CryptoPP::SHA1>>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, class CryptoPP::DSA2<class CryptoPP::SHA1>>`, `CryptoPP::DL_SignerBase<class CryptoPP::Integer>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>`, `CryptoPP::PK_Signer`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PrivateKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b668` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>>` · TD `0x143aa6bb0` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DSA2<class CryptoPP:`<br>`:SHA1>, struct`<br>`CryptoPP::`<br>`DL_Keys_DSA, class`<br>`CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_WithSig`<br>`naturePairwiseConsist`<br>`encyTest<class`<br>`CryptoPP::`<br>`DL_PrivateKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA>`<br>`, class CryptoPP::`<br>`DSA2<class CryptoPP:`<br>`:SHA1>>>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DSA2<class CryptoPP:`<br>`:SHA1>, struct`<br>`CryptoPP::`<br>`DL_Keys_DSA, class`<br>`CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_WithSig`<br>`naturePairwiseConsist`<br>`encyTest<class`<br>`CryptoPP::`<br>`DL_PrivateKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA>`<br>`, class CryptoPP::`<br>`DSA2<class CryptoPP:`<br>`:SHA1>>>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::DSA2<`<br>`class CryptoPP::`<br>`SHA1>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_SignerBase<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Signer, class`<br>`CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Signer` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b668` · subobject +0x0 · 19 slots

COL `0x1432da990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cbe0` | `FUN_14232cbe0` | - |
| 1 | `0x142349560` | `FUN_142349560` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x1423413c0` | `FUN_1423413c0` | - |
| 4 | `0x1423415b0` | `FUN_1423415b0` | - |
| 5 | `0x1423403d0` | `FUN_1423403d0` | - |
| 6 | `0x14232f170` | `FUN_14232f170` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345c10` | `FUN_142345c10` | - |
| 9 | `0x142342880` | `FUN_142342880` | - |
| 10 | `0x14233fdf0` | `FUN_14233fdf0` | - |
| 11 | `0x142307740` | `FUN_142307740` | - |
| 12 | `0x142349010` | `FUN_142349010` | - |
| 13 | `0x142307790` | `FUN_142307790` | - |
| 14 | `0x142307820` | `FUN_142307820` | - |
| 15 | `0x14233cc00` | `FUN_14233cc00` | - |
| 16 | `0x14233a4d0` | `FUN_14233a4d0` | - |
| 17 | `0x14233a280` | `FUN_14233a280` | - |
| 18 | `0x142339dd0` | `FUN_142339dd0` | - |

### Vftable `0x14312b708` · subobject +0x8 · 7 slots

COL `0x1432dadf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb04` | `FUN_14232bb04` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232dde0` | `FUN_14232dde0` | - |
| 3 | `0x14232d6d0` | `FUN_14232d6d0` | - |
| 4 | `0x14233a350` | `FUN_14233a350` | - |
| 5 | `0x14232d730` | `FUN_14232d730` | - |
| 6 | `0x14233a990` | `FUN_14233a990` | - |

### Vftable `0x14312b748` · subobject +0x10 · 2 slots

COL `0x1432dae18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d670` | `FUN_14232d670` | - |
| 1 | `0x14233a2f0` | `FUN_14233a2f0` | - |

## CryptoPP::DL_SimpleKeyAgreementDomainBase<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SimpleKeyAgreementDomainBase<class CryptoPP::Integer>` · TD `0x143aa3ca0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SymmetricEncryptionAlgorithm

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SymmetricEncryptionAlgorithm` · TD `0x143aa81c8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_VerifierBase<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_VerifierBase<class CryptoPP::Integer>` · TD `0x143aa75c0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>` · TD `0x143aa5ae0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>` · TD `0x143aa6a80` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>>

**class** · size 0x260 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::EC2N>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::EC2N>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>`, `CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>>`, `CryptoPP::PK_Verifier`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PublicKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b248` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>>` · TD `0x143aa54c0` · 3 RTTI vftables, 30 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`struct CryptoPP::`<br>`EC2NPoint>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>,`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256>, class`<br>`CryptoPP::`<br>`DL_PublicKey_EC<`<br>`class CryptoPP::`<br>`EC2N>>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`struct CryptoPP::`<br>`EC2NPoint>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>,`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256>, class`<br>`CryptoPP::`<br>`DL_PublicKey_EC<`<br>`class CryptoPP::`<br>`EC2N>>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`struct CryptoPP::`<br>`EC2NPoint>, class`<br>`CryptoPP::DL_SS<`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_VerifierBase<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Verifier, class`<br>`CryptoPP::`<br>`DL_PublicKey<struct`<br>`CryptoPP::`<br>`EC2NPoint>>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Verifier` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PublicKey<struct`<br>`CryptoPP::`<br>`EC2NPoint>>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b248` · subobject +0x0 · 21 slots

COL `0x1432d9af0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cc60` | `FUN_14232cc60` | - |
| 1 | `0x1423495f0` | `FUN_1423495f0` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x142341430` | `FUN_142341430` | - |
| 4 | `0x1423415c0` | `FUN_1423415c0` | - |
| 5 | `0x1423403e0` | `FUN_1423403e0` | - |
| 6 | `0x14232f190` | `FUN_14232f190` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345c30` | `FUN_142345c30` | - |
| 9 | `0x1423428e0` | `FUN_1423428e0` | - |
| 10 | `0x14233fea0` | `FUN_14233fea0` | - |
| 11 | `0x142308750` | `FUN_142308750` | - |
| 12 | `0x14234eac0` | `FUN_14234eac0` | - |
| 13 | `0x1423087a0` | `FUN_1423087a0` | - |
| 14 | `0x142307390` | `FUN_142307390` | - |
| 15 | `0x142344fa0` | `FUN_142344fa0` | - |
| 16 | `0x1423073e0` | `FUN_1423073e0` | - |
| 17 | `0x14233cc10` | `FUN_14233cc10` | - |
| 18 | `0x14233a4e0` | `FUN_14233a4e0` | - |
| 19 | `0x14233a290` | `FUN_14233a290` | - |
| 20 | `0x142339de0` | `FUN_142339de0` | - |

### Vftable `0x14312b2f8` · subobject +0x8 · 7 slots

COL `0x1432d9f50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb10` | `FUN_14232bb10` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232de00` | `FUN_14232de00` | - |
| 3 | `0x14232d6f0` | `FUN_14232d6f0` | - |
| 4 | `0x14233a370` | `FUN_14233a370` | - |
| 5 | `0x14232d740` | `FUN_14232d740` | - |
| 6 | `0x14233aa90` | `FUN_14233aa90` | - |

### Vftable `0x14312b338` · subobject +0x10 · 2 slots

COL `0x1432d9f78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d680` | `FUN_14232d680` | - |
| 1 | `0x14233a300` | `FUN_14233a300` | - |

## CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>>

**class** · size 0x238 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::ECP>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::ECP>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>`, `CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>>`, `CryptoPP::PK_Verifier`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PublicKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b478` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>>` · TD `0x143aa6470` · 3 RTTI vftables, 30 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`struct CryptoPP::`<br>`ECPPoint>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>,`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256>, class`<br>`CryptoPP::`<br>`DL_PublicKey_EC<`<br>`class CryptoPP::`<br>`ECP>>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`struct CryptoPP::`<br>`ECPPoint>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>,`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256>, class`<br>`CryptoPP::`<br>`DL_PublicKey_EC<`<br>`class CryptoPP::`<br>`ECP>>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`struct CryptoPP::`<br>`ECPPoint>, class`<br>`CryptoPP::DL_SS<`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_VerifierBase<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Verifier, class`<br>`CryptoPP::`<br>`DL_PublicKey<struct`<br>`CryptoPP::`<br>`ECPPoint>>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Verifier` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PublicKey<struct`<br>`CryptoPP::`<br>`ECPPoint>>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b478` · subobject +0x0 · 21 slots

COL `0x1432da4e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ccb0` | `FUN_14232ccb0` | - |
| 1 | `0x142349690` | `FUN_142349690` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x1423414a0` | `FUN_1423414a0` | - |
| 4 | `0x1423415d0` | `FUN_1423415d0` | - |
| 5 | `0x1423403f0` | `FUN_1423403f0` | - |
| 6 | `0x14232f1b0` | `FUN_14232f1b0` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345c50` | `FUN_142345c50` | - |
| 9 | `0x142342940` | `FUN_142342940` | - |
| 10 | `0x14233ffa0` | `FUN_14233ffa0` | - |
| 11 | `0x142308750` | `FUN_142308750` | - |
| 12 | `0x14234ed30` | `FUN_14234ed30` | - |
| 13 | `0x1423087a0` | `FUN_1423087a0` | - |
| 14 | `0x142307390` | `FUN_142307390` | - |
| 15 | `0x142345310` | `FUN_142345310` | - |
| 16 | `0x1423073e0` | `FUN_1423073e0` | - |
| 17 | `0x14233cc20` | `FUN_14233cc20` | - |
| 18 | `0x14233a4f0` | `FUN_14233a4f0` | - |
| 19 | `0x14233a2a0` | `FUN_14233a2a0` | - |
| 20 | `0x142339df0` | `FUN_142339df0` | - |

### Vftable `0x14312b528` · subobject +0x8 · 7 slots

COL `0x1432da940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb1c` | `FUN_14232bb1c` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232de20` | `FUN_14232de20` | - |
| 3 | `0x14232d6f0` | `FUN_14232d6f0` | - |
| 4 | `0x14233a370` | `FUN_14233a370` | - |
| 5 | `0x14232d750` | `FUN_14232d750` | - |
| 6 | `0x14233aa90` | `FUN_14233aa90` | - |

### Vftable `0x14312b568` · subobject +0x10 · 2 slots

COL `0x1432da968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d690` | `FUN_14232d690` | - |
| 1 | `0x14233a310` | `FUN_14233a310` | - |

## CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>>

**class** · size 0x190 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>>`, `CryptoPP::DL_VerifierBase<class CryptoPP::Integer>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>`, `CryptoPP::PK_Verifier`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PublicKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312f878` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>>` · TD `0x143aa8e10` · 3 RTTI vftables, 30 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1, int>, struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PublicKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>`<br>`>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1, int>, struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PublicKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>`<br>`>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::DL_SS<`<br>`struct CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1, int>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Verifier, class`<br>`CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>`<br>`>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Verifier` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>`<br>`>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312f878` · subobject +0x0 · 21 slots

COL `0x1432dd4b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374ff0` | `FUN_142374ff0` | - |
| 1 | `0x142349730` | `FUN_142349730` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x142341510` | `FUN_142341510` | - |
| 4 | `0x1423415e0` | `FUN_1423415e0` | - |
| 5 | `0x142340400` | `FUN_142340400` | - |
| 6 | `0x14232f1d0` | `FUN_14232f1d0` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345c70` | `FUN_142345c70` | - |
| 9 | `0x142378820` | `FUN_142378820` | - |
| 10 | `0x1423400a0` | `FUN_1423400a0` | - |
| 11 | `0x142308750` | `FUN_142308750` | - |
| 12 | `0x14234efa0` | `FUN_14234efa0` | - |
| 13 | `0x1423087a0` | `FUN_1423087a0` | - |
| 14 | `0x142307390` | `FUN_142307390` | - |
| 15 | `0x142345680` | `FUN_142345680` | - |
| 16 | `0x1423073e0` | `FUN_1423073e0` | - |
| 17 | `0x142378110` | `FUN_142378110` | - |
| 18 | `0x142378090` | `FUN_142378090` | - |
| 19 | `0x142377e60` | `FUN_142377e60` | - |
| 20 | `0x142377e20` | `FUN_142377e20` | - |

### Vftable `0x14312f928` · subobject +0x8 · 7 slots

COL `0x1432dd788` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423749d4` | `FUN_1423749d4` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142375310` | `FUN_142375310` | - |
| 3 | `0x14232d6f0` | `FUN_14232d6f0` | - |
| 4 | `0x14233a370` | `FUN_14233a370` | - |
| 5 | `0x142375230` | `FUN_142375230` | - |
| 6 | `0x14233aa90` | `FUN_14233aa90` | - |

### Vftable `0x14312f968` · subobject +0x10 · 2 slots

COL `0x1432dd7b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423751d0` | `FUN_1423751d0` | - |
| 1 | `0x142377f00` | `FUN_142377f00` | - |

## CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>>

**class** · size 0x190 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>>`, `CryptoPP::DL_VerifierBase<class CryptoPP::Integer>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>`, `CryptoPP::PK_Verifier`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PublicKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312fa78` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>>` · TD `0x143aa9a10` · 3 RTTI vftables, 30 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1, int>, struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PublicKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>`<br>`>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1, int>, struct`<br>`CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PublicKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>`<br>`>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::DL_SS<`<br>`struct CryptoPP::`<br>`DL_SignatureKeys_GFP,`<br>`class CryptoPP::`<br>`DL_Algorithm_NR<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_NR,`<br>`class CryptoPP::`<br>`SHA1, int>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Verifier, class`<br>`CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>`<br>`>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Verifier` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>`<br>`>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312fa78` · subobject +0x0 · 21 slots

COL `0x1432ddd28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142375030` | `FUN_142375030` | - |
| 1 | `0x142349730` | `FUN_142349730` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x142341510` | `FUN_142341510` | - |
| 4 | `0x1423415e0` | `FUN_1423415e0` | - |
| 5 | `0x142340400` | `FUN_142340400` | - |
| 6 | `0x14232f1d0` | `FUN_14232f1d0` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345c70` | `FUN_142345c70` | - |
| 9 | `0x142378860` | `FUN_142378860` | - |
| 10 | `0x1423400a0` | `FUN_1423400a0` | - |
| 11 | `0x142308750` | `FUN_142308750` | - |
| 12 | `0x14234efa0` | `FUN_14234efa0` | - |
| 13 | `0x1423087a0` | `FUN_1423087a0` | - |
| 14 | `0x142307390` | `FUN_142307390` | - |
| 15 | `0x142345680` | `FUN_142345680` | - |
| 16 | `0x1423073e0` | `FUN_1423073e0` | - |
| 17 | `0x142378120` | `FUN_142378120` | - |
| 18 | `0x1423780a0` | `FUN_1423780a0` | - |
| 19 | `0x142377e70` | `FUN_142377e70` | - |
| 20 | `0x142377e30` | `FUN_142377e30` | - |

### Vftable `0x14312fb28` · subobject +0x8 · 7 slots

COL `0x1432ddff8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423749e0` | `FUN_1423749e0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142375330` | `FUN_142375330` | - |
| 3 | `0x14232d6f0` | `FUN_14232d6f0` | - |
| 4 | `0x14233a370` | `FUN_14233a370` | - |
| 5 | `0x142375240` | `FUN_142375240` | - |
| 6 | `0x14233aa90` | `FUN_14233aa90` | - |

### Vftable `0x14312fb68` · subobject +0x10 · 2 slots

COL `0x1432de020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423751e0` | `FUN_1423751e0` | - |
| 1 | `0x142377f10` | `FUN_142377f10` | - |

## CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>>

**class** · size 0x190 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_DSA>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_DSA>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, class CryptoPP::DSA2<class CryptoPP::SHA1>>`, `CryptoPP::DL_VerifierBase<class CryptoPP::Integer>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>`, `CryptoPP::PK_Verifier`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PublicKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b760` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_VerifierImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>>` · TD `0x143aa71b0` · 3 RTTI vftables, 30 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DSA2<class CryptoPP:`<br>`:SHA1>, struct`<br>`CryptoPP::`<br>`DL_Keys_DSA, class`<br>`CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PublicKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA>`<br>`>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DSA2<class CryptoPP:`<br>`:SHA1>, struct`<br>`CryptoPP::`<br>`DL_Keys_DSA, class`<br>`CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA1>, class`<br>`CryptoPP::`<br>`DL_PublicKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA>`<br>`>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::DSA2<`<br>`class CryptoPP::`<br>`SHA1>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_VerifierBase<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Verifier, class`<br>`CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>`<br>`>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Verifier` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>`<br>`>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b760` · subobject +0x0 · 21 slots

COL `0x1432dae40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cd00` | `FUN_14232cd00` | - |
| 1 | `0x142349730` | `FUN_142349730` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x142341510` | `FUN_142341510` | - |
| 4 | `0x1423415e0` | `FUN_1423415e0` | - |
| 5 | `0x142340400` | `FUN_142340400` | - |
| 6 | `0x14232f1d0` | `FUN_14232f1d0` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345c70` | `FUN_142345c70` | - |
| 9 | `0x1423429a0` | `FUN_1423429a0` | - |
| 10 | `0x1423400a0` | `FUN_1423400a0` | - |
| 11 | `0x142308750` | `FUN_142308750` | - |
| 12 | `0x14234efa0` | `FUN_14234efa0` | - |
| 13 | `0x1423087a0` | `FUN_1423087a0` | - |
| 14 | `0x142307390` | `FUN_142307390` | - |
| 15 | `0x142345680` | `FUN_142345680` | - |
| 16 | `0x1423073e0` | `FUN_1423073e0` | - |
| 17 | `0x14233cc30` | `FUN_14233cc30` | - |
| 18 | `0x14233a500` | `FUN_14233a500` | - |
| 19 | `0x14233a2b0` | `FUN_14233a2b0` | - |
| 20 | `0x142339e00` | `FUN_142339e00` | - |

### Vftable `0x14312b810` · subobject +0x8 · 7 slots

COL `0x1432db2a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb28` | `FUN_14232bb28` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232de40` | `FUN_14232de40` | - |
| 3 | `0x14232d6f0` | `FUN_14232d6f0` | - |
| 4 | `0x14233a370` | `FUN_14233a370` | - |
| 5 | `0x14232d760` | `FUN_14232d760` | - |
| 6 | `0x14233aa90` | `FUN_14233aa90` | - |

### Vftable `0x14312b850` · subobject +0x10 · 2 slots

COL `0x1432db2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d6a0` | `FUN_14232d6a0` | - |
| 1 | `0x14233a320` | `FUN_14233a320` | - |

## CryptoPP::EC2N

**class** · size 0x78 (scan) · bases `CryptoPP::AbstractGroup<struct CryptoPP::EC2NPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x143126118` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::EC2N` · TD `0x143aa23f8` · 1 RTTI vftables, 13 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AbstractGroup<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143126118` · subobject +0x0 · 13 slots

COL `0x1432d76c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d100` | `FUN_14232d100` | - |
| 1 | `0x142381ee0` | `FUN_142381ee0` | - |
| 2 | `0x142381f60` | `FUN_142381f60` | - |
| 3 | `0x142381220` | `FUN_142381220` | - |
| 4 | `0x142381f70` | `FUN_142381f70` | - |
| 5 | `0x142340270` | `FUN_142340270` | - |
| 6 | `0x142381b20` | `FUN_142381b20` | - |
| 7 | `0x14234c300` | `FUN_14234c300` | - |
| 8 | `0x14232d7a0` | `FUN_14232d7a0` | - |
| 9 | `0x142345cf0` | `FUN_142345cf0` | - |
| 10 | `0x142347340` | `FUN_142347340` | - |
| 11 | `0x142333450` | `FUN_142333450` | - |
| 12 | `0x1423498f0` | `FUN_1423498f0` | - |

## CryptoPP::ECB_OneWay

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ECB_OneWay` · TD `0x143aa29f0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ECP

**class** · size 0xb8 (scan) · bases `CryptoPP::AbstractGroup<struct CryptoPP::ECPPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x143126288` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ECP` · TD `0x143aa23d0` · 1 RTTI vftables, 13 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AbstractGroup<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143126288` · subobject +0x0 · 13 slots

COL `0x1432d7988` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d140` | `FUN_14232d140` | - |
| 1 | `0x142384d60` | `FUN_142384d60` | - |
| 2 | `0x142384fd0` | `FUN_142384fd0` | - |
| 3 | `0x142383a70` | `FUN_142383a70` | - |
| 4 | `0x142384fe0` | `FUN_142384fe0` | - |
| 5 | `0x142340280` | `FUN_142340280` | - |
| 6 | `0x142384660` | `FUN_142384660` | - |
| 7 | `0x14234c3b0` | `FUN_14234c3b0` | - |
| 8 | `0x14232d7f0` | `FUN_14232d7f0` | - |
| 9 | `0x142345d40` | `FUN_142345d40` | - |
| 10 | `0x142385190` | `FUN_142385190` | - |
| 11 | `0x142383da0` | `FUN_142383da0` | - |
| 12 | `0x142385230` | `FUN_142385230` | - |

## CryptoPP::EcPrecomputation<class CryptoPP::EC2N>

**class** · size unknown · bases `CryptoPP::DL_GroupPrecomputation<struct CryptoPP::EC2NPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x143126250` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::EcPrecomputation<class CryptoPP::EC2N>` · TD `0x143aa41c0` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupPrecomputation<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143126250` · subobject +0x0 · 6 slots

COL `0x1432d78b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142341f10` | `FUN_142341f10` | - |
| 1 | `0x142335400` | `FUN_142335400` | - |
| 2 | `0x1423357e0` | `FUN_1423357e0` | - |
| 3 | `0x142339f30` | `FUN_142339f30` | - |
| 4 | `0x1423322f0` | `FUN_1423322f0` | - |
| 5 | `0x142335e50` | `FUN_142335e50` | - |

## CryptoPP::EcPrecomputation<class CryptoPP::ECP>

**class** · size unknown · bases `CryptoPP::DL_GroupPrecomputation<struct CryptoPP::ECPPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x1431263c0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::EcPrecomputation<class CryptoPP::ECP>` · TD `0x143aa4370` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupPrecomputation<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431263c0` · subobject +0x0 · 6 slots

COL `0x1432d7b78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142341f40` | `FUN_142341f40` | - |
| 1 | `0x1423354c0` | `FUN_1423354c0` | - |
| 2 | `0x1423358a0` | `FUN_1423358a0` | - |
| 3 | `0x142339f40` | `FUN_142339f40` | - |
| 4 | `0x142332310` | `FUN_142332310` | - |
| 5 | `0x142335e60` | `FUN_142335e60` | - |

## CryptoPP::Empty

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Empty` · TD `0x143a59418` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::EqualityComparisonFilter::MismatchDetected

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::EqualityComparisonFilter` · vftable `0x14312c7b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::EqualityComparisonFilter::MismatchDetected` · TD `0x143aa78d0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312c7b0` · subobject +0x0 · 2 slots

COL `0x1432db890` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142355c60` | `FUN_142355c60` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::EuclideanDomainOf<class CryptoPP::Integer>

**class** · size 0x68 (scan) · bases `CryptoPP::AbstractEuclideanDomain<class CryptoPP::Integer>`, `CryptoPP::AbstractRing<class CryptoPP::Integer>`, `CryptoPP::AbstractGroup<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x14312dad0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::EuclideanDomainOf<class CryptoPP::Integer>` · TD `0x143aa7bb0` · 1 RTTI vftables, 26 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AbstractEuclideanDomain<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::`<br>`AbstractRing<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312dad0` · subobject +0x0 · 26 slots

COL `0x1432dbd20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14235d450` | `FUN_14235d450` | - |
| 1 | `0x142366ea0` | `FUN_142366ea0` | - |
| 2 | `0x142368620` | `FUN_142368620` | - |
| 3 | `0x14235d830` | `FUN_14235d830` | - |
| 4 | `0x142368630` | `FUN_142368630` | - |
| 5 | `0x142340250` | `FUN_142340250` | - |
| 6 | `0x142366c10` | `FUN_142366c10` | - |
| 7 | `0x14236cb10` | `FUN_14236cb10` | - |
| 8 | `0x14235d6d0` | `FUN_14235d6d0` | - |
| 9 | `0x14236bac0` | `FUN_14236bac0` | - |
| 10 | `0x142347460` | `FUN_142347460` | - |
| 11 | `0x142334200` | `FUN_142334200` | - |
| 12 | `0x14234a7c0` | `FUN_14234a7c0` | - |
| 13 | `0x142369090` | `FUN_142369090` | - |
| 14 | `0x142369800` | `FUN_142369800` | - |
| 15 | `0x142369a70` | `FUN_142369a70` | - |
| 16 | `0x142369810` | `FUN_142369810` | - |
| 17 | `0x14236c4d0` | `FUN_14236c4d0` | - |
| 18 | `0x142365d80` | `FUN_142365d80` | - |
| 19 | `0x142336880` | `FUN_142336880` | - |
| 20 | `0x142332ac0` | `FUN_142332ac0` | - |
| 21 | `0x1423497e0` | `FUN_1423497e0` | - |
| 22 | `0x142341830` | `FUN_142341830` | - |
| 23 | `0x142366bf0` | `FUN_142366bf0` | - |
| 24 | `0x142369390` | `FUN_142369390` | - |
| 25 | `0x142337410` | `FUN_142337410` | - |

## CryptoPP::EuclideanDomainOf<class CryptoPP::PolynomialMod2>

**class** · size 0x48 (scan) · bases `CryptoPP::AbstractEuclideanDomain<class CryptoPP::PolynomialMod2>`, `CryptoPP::AbstractRing<class CryptoPP::PolynomialMod2>`, `CryptoPP::AbstractGroup<class CryptoPP::PolynomialMod2>` (RTTI) · namespace `CryptoPP` · vftable `0x143125de0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::EuclideanDomainOf<class CryptoPP::PolynomialMod2>` · TD `0x143aa3fe0` · 1 RTTI vftables, 26 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AbstractEuclideanDomain<`<br>`class CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::`<br>`AbstractRing<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143125de0` · subobject +0x0 · 26 slots

COL `0x1432d7500` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cd40` | `FUN_14232cd40` | - |
| 1 | `0x142336770` | `FUN_142336770` | - |
| 2 | `0x14233e9e0` | `FUN_14233e9e0` | - |
| 3 | `0x14232d900` | `FUN_14232d900` | - |
| 4 | `0x1423401a0` | `FUN_1423401a0` | - |
| 5 | `0x142340260` | `FUN_142340260` | - |
| 6 | `0x1423365c0` | `FUN_1423365c0` | - |
| 7 | `0x14234c570` | `FUN_14234c570` | - |
| 8 | `0x14232d880` | `FUN_14232d880` | - |
| 9 | `0x142345dd0` | `FUN_142345dd0` | - |
| 10 | `0x1423474e0` | `FUN_1423474e0` | - |
| 11 | `0x142334650` | `FUN_142334650` | - |
| 12 | `0x14234ae90` | `FUN_14234ae90` | - |
| 13 | `0x1423404d0` | `FUN_1423404d0` | - |
| 14 | `0x142341850` | `FUN_142341850` | - |
| 15 | `0x142341cf0` | `FUN_142341cf0` | - |
| 16 | `0x142341920` | `FUN_142341920` | - |
| 17 | `0x14234b5a0` | `FUN_14234b5a0` | - |
| 18 | `0x1423364b0` | `FUN_1423364b0` | - |
| 19 | `0x142336900` | `FUN_142336900` | - |
| 20 | `0x142332b20` | `FUN_142332b20` | - |
| 21 | `0x142349830` | `FUN_142349830` | - |
| 22 | `0x142341840` | `FUN_142341840` | - |
| 23 | `0x142336560` | `FUN_142336560` | - |
| 24 | `0x142341770` | `FUN_142341770` | - |
| 25 | `0x142337580` | `FUN_142337580` | - |

## CryptoPP::Exception

**class** · size 0x40 (scan) · bases `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x142d30650` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Exception` · TD `0x143a57e20` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30650` · subobject +0x0 · 2 slots

COL `0x14322f1c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fbd0` | `Exception::CryptoPP::~CryptoPP` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::Filter

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Filter` · TD `0x143a585a8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::FilterPutSpaceHelper

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::FilterPutSpaceHelper` · TD `0x143aa1338` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::FilterWithBufferedInput

**class** · size 0x1 (scan) · bases `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x14311d890` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::FilterWithBufferedInput` · TD `0x143a586a8` · 2 RTTI vftables, 59 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311d890` · subobject +0x0 · 56 slots

COL `0x1432d2ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423116c0` | `FUN_1423116c0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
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
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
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
| 47 | `0x140390830` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerivedAndReturnNewSizes` | - |
| 48 | `0x140390820` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerived` | - |
| 49 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 50 | `0x140390ba0` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPutSingle` | - |
| 51 | `0x1423141f0` | `FUN_1423141f0` | - |
| 52 | `0x142314130` | `FUN_142314130` | - |
| 53 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 54 | `0x140390700` | `CryptoPP::FilterWithBufferedInput::`<br>`FlushDerived` | - |
| 55 | `0x140390b80` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPut` | - |

### Vftable `0x14311da58` · subobject +0x8 · 3 slots

COL `0x1432d2f10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311494` | `FUN_142311494` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::FixedBlockSize<16>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::FixedBlockSize<16>` · TD `0x143a58f18` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::GeneratableCryptoMaterial

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::GeneratableCryptoMaterial` · TD `0x143aa26c8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::GF2NP

**class** · size 0x80 (scan) · bases `CryptoPP::QuotientRing<class CryptoPP::EuclideanDomainOf<class CryptoPP::PolynomialMod2>>`, `CryptoPP::AbstractRing<class CryptoPP::PolynomialMod2>`, `CryptoPP::AbstractGroup<class CryptoPP::PolynomialMod2>` (RTTI) · namespace `CryptoPP` · vftable `0x143125f78` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::GF2NP` · TD `0x143aa3de0` · 1 RTTI vftables, 25 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`QuotientRing<class`<br>`CryptoPP::`<br>`EuclideanDomainOf<`<br>`class CryptoPP::`<br>`PolynomialMod2>>` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::`<br>`AbstractRing<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143125f78` · subobject +0x0 · 25 slots

COL `0x1432d75b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d180` | `FUN_14232d180` | - |
| 1 | `0x142336810` | `FUN_142336810` | - |
| 2 | `0x14233e9f0` | `FUN_14233e9f0` | - |
| 3 | `0x14232d970` | `FUN_14232d970` | - |
| 4 | `0x142340200` | `FUN_142340200` | - |
| 5 | `0x142340260` | `FUN_142340260` | - |
| 6 | `0x142336630` | `FUN_142336630` | - |
| 7 | `0x14234c5e0` | `FUN_14234c5e0` | - |
| 8 | `0x14232d890` | `FUN_14232d890` | - |
| 9 | `0x142345de0` | `FUN_142345de0` | - |
| 10 | `0x1423474e0` | `FUN_1423474e0` | - |
| 11 | `0x142334650` | `FUN_142334650` | - |
| 12 | `0x14234ae90` | `FUN_14234ae90` | - |
| 13 | `0x142340530` | `FUN_142340530` | - |
| 14 | `0x142341860` | `FUN_142341860` | - |
| 15 | `0x142341d60` | `FUN_142341d60` | - |
| 16 | `0x1423419b0` | `FUN_1423419b0` | - |
| 17 | `0x14234b600` | `FUN_14234b600` | - |
| 18 | `0x142336430` | `FUN_142336430` | - |
| 19 | `0x142336900` | `FUN_142336900` | - |
| 20 | `0x142332b20` | `FUN_142332b20` | - |
| 21 | `0x142349830` | `FUN_142349830` | - |
| 22 | `0x142341840` | `FUN_142341840` | - |
| 23 | `0x142334eb0` | `FUN_142334eb0` | - |
| 24 | `0x142335d40` | `FUN_142335d40` | - |

## CryptoPP::GF2NPP

**class** · size 0x90 (scan) · bases `CryptoPP::GF2NP`, `CryptoPP::QuotientRing<class CryptoPP::EuclideanDomainOf<class CryptoPP::PolynomialMod2>>`, `CryptoPP::AbstractRing<class CryptoPP::PolynomialMod2>`, `CryptoPP::AbstractGroup<class CryptoPP::PolynomialMod2>` (RTTI) · namespace `CryptoPP` · vftable `0x143126048` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::GF2NPP` · TD `0x143aa4030` · 1 RTTI vftables, 25 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::GF2NP` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `CryptoPP::`<br>`QuotientRing<class`<br>`CryptoPP::`<br>`EuclideanDomainOf<`<br>`class CryptoPP::`<br>`PolynomialMod2>>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CryptoPP::`<br>`AbstractRing<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143126048` · subobject +0x0 · 25 slots

COL `0x1432d75e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d1c0` | `FUN_14232d1c0` | - |
| 1 | `0x142336810` | `FUN_142336810` | - |
| 2 | `0x14233e9f0` | `FUN_14233e9f0` | - |
| 3 | `0x14232d970` | `FUN_14232d970` | - |
| 4 | `0x142340200` | `FUN_142340200` | - |
| 5 | `0x142340260` | `FUN_142340260` | - |
| 6 | `0x142336630` | `FUN_142336630` | - |
| 7 | `0x14234c5e0` | `FUN_14234c5e0` | - |
| 8 | `0x14232d890` | `FUN_14232d890` | - |
| 9 | `0x142345de0` | `FUN_142345de0` | - |
| 10 | `0x1423474e0` | `FUN_1423474e0` | - |
| 11 | `0x142334650` | `FUN_142334650` | - |
| 12 | `0x14234ae90` | `FUN_14234ae90` | - |
| 13 | `0x142340530` | `FUN_142340530` | - |
| 14 | `0x142341860` | `FUN_142341860` | - |
| 15 | `0x142341d60` | `FUN_142341d60` | - |
| 16 | `0x1423419b0` | `FUN_1423419b0` | - |
| 17 | `0x14234b600` | `FUN_14234b600` | - |
| 18 | `0x142336430` | `FUN_142336430` | - |
| 19 | `0x142336900` | `FUN_142336900` | - |
| 20 | `0x142332b20` | `FUN_142332b20` | - |
| 21 | `0x142349830` | `FUN_142349830` | - |
| 22 | `0x142341840` | `FUN_142341840` | - |
| 23 | `0x142334ef0` | `FUN_142334ef0` | - |
| 24 | `0x14237d0a0` | `FUN_14237d0a0` | - |

## CryptoPP::GF2NT

**class** · size 0xa0 (scan) · bases `CryptoPP::GF2NP`, `CryptoPP::QuotientRing<class CryptoPP::EuclideanDomainOf<class CryptoPP::PolynomialMod2>>`, `CryptoPP::AbstractRing<class CryptoPP::PolynomialMod2>`, `CryptoPP::AbstractGroup<class CryptoPP::PolynomialMod2>` (RTTI) · namespace `CryptoPP` · vftable `0x143130c58` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::GF2NT` · TD `0x143aab188` · 1 RTTI vftables, 25 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::GF2NP` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `CryptoPP::`<br>`QuotientRing<class`<br>`CryptoPP::`<br>`EuclideanDomainOf<`<br>`class CryptoPP::`<br>`PolynomialMod2>>` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CryptoPP::`<br>`AbstractRing<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143130c58` · subobject +0x0 · 25 slots

COL `0x1432dec80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14237c640` | `FUN_14237c640` | - |
| 1 | `0x142336810` | `FUN_142336810` | - |
| 2 | `0x14233e9f0` | `FUN_14233e9f0` | - |
| 3 | `0x14232d970` | `FUN_14232d970` | - |
| 4 | `0x142340200` | `FUN_142340200` | - |
| 5 | `0x142340260` | `FUN_142340260` | - |
| 6 | `0x142336630` | `FUN_142336630` | - |
| 7 | `0x14234c5e0` | `FUN_14234c5e0` | - |
| 8 | `0x14232d890` | `FUN_14232d890` | - |
| 9 | `0x142345de0` | `FUN_142345de0` | - |
| 10 | `0x1423474e0` | `FUN_1423474e0` | - |
| 11 | `0x142334650` | `FUN_142334650` | - |
| 12 | `0x14234ae90` | `FUN_14234ae90` | - |
| 13 | `0x142340530` | `FUN_142340530` | - |
| 14 | `0x142341860` | `FUN_142341860` | - |
| 15 | `0x14237ef60` | `FUN_14237ef60` | - |
| 16 | `0x14237e740` | `FUN_14237e740` | - |
| 17 | `0x142380110` | `FUN_142380110` | - |
| 18 | `0x142336430` | `FUN_142336430` | - |
| 19 | `0x142336900` | `FUN_142336900` | - |
| 20 | `0x142332b20` | `FUN_142332b20` | - |
| 21 | `0x142349830` | `FUN_142349830` | - |
| 22 | `0x142341840` | `FUN_142341840` | - |
| 23 | `0x14237cfc0` | `FUN_14237cfc0` | - |
| 24 | `0x14237d290` | `FUN_14237d290` | - |

## CryptoPP::Grouper

**class** · size 0x70 (scan) · bases `CryptoPP::Bufferless<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x142d30e70` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Grouper` · TD `0x143a58788` · 2 RTTI vftables, 50 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::Filter>` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30e70` · subobject +0x0 · 47 slots

COL `0x1432300d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fc10` | `Grouper::CryptoPP::~CryptoPP` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x142316c50` | `CryptoPP::Grouper::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1423165f0` | `CryptoPP::Grouper::IsolatedInitialize` | - |
| 8 | `0x140390880` | `Bufferless::IsolatedFlush` | - |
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
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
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

### Vftable `0x142d30ff0` · subobject +0x8 · 3 slots

COL `0x143230190` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038f96c` | `Grouper::CryptoPP::~CryptoPP` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::HashFilter

**class** · size 0xa0 (scan) · bases `CryptoPP::Bufferless<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable`, `CryptoPP::FilterPutSpaceHelper` (RTTI) · namespace `CryptoPP` · vftable `0x14311dc60` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::HashFilter` · TD `0x143aa1370` · 2 RTTI vftables, 50 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::Filter>` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`FilterPutSpaceHelper` | 48 | -1 | 0 | 0 | 77 | - |

### Vftable `0x14311dc60` · subobject +0x0 · 47 slots

COL `0x1432d3118` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311740` | `FUN_142311740` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142311b50` | `FUN_142311b50` | - |
| 3 | `0x142312640` | `FUN_142312640` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x142314810` | `FUN_142314810` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1423135f0` | `FUN_1423135f0` | - |
| 8 | `0x140390880` | `Bufferless::IsolatedFlush` | - |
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
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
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

### Vftable `0x14311dde0` · subobject +0x8 · 3 slots

COL `0x1432d3200` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423114a0` | `FUN_1423114a0` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::HashInputTooLong

**class** · size 0x40 (scan) · bases `CryptoPP::InvalidDataFormat`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x14311cc50` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::HashInputTooLong` · TD `0x143aa0f70` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InvalidDataFormat` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311cc50` · subobject +0x0 · 2 slots

COL `0x1432d2c38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142309e80` | `FUN_142309e80` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::HashTransformation

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::HashTransformation` · TD `0x143a58088` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::HashVerificationFilter

**class** · size 0xb8 (scan) · bases `CryptoPP::FilterWithBufferedInput`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x14311de18` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::HashVerificationFilter` · TD `0x143aa13a0` · 2 RTTI vftables, 59 slots · flags: rtti-only, nested-class, sdk, size-scan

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

### Vftable `0x14311de18` · subobject +0x0 · 56 slots

COL `0x1432d3228` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423117c0` | `FUN_1423117c0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142311b70` | `FUN_142311b70` | - |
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
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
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
| 47 | `0x142312fa0` | `FUN_142312fa0` | - |
| 48 | `0x140390820` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerived` | - |
| 49 | `0x1423126f0` | `FUN_1423126f0` | - |
| 50 | `0x140390ba0` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPutSingle` | - |
| 51 | `0x142314240` | `FUN_142314240` | - |
| 52 | `0x142314130` | `FUN_142314130` | - |
| 53 | `0x142313830` | `FUN_142313830` | - |
| 54 | `0x140390700` | `CryptoPP::FilterWithBufferedInput::`<br>`FlushDerived` | - |
| 55 | `0x140390b80` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPut` | - |

### Vftable `0x14311dfe0` · subobject +0x8 · 3 slots

COL `0x1432d32e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423114ac` | `FUN_1423114ac` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::HashVerificationFilter::HashVerificationFailed

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::HashVerificationFilter` · vftable `0x14311de00` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::HashVerificationFilter::HashVerificationFailed` · TD `0x143aa10d0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311de00` · subobject +0x0 · 2 slots

COL `0x1432d3308` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311780` | `FUN_142311780` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::HexDecoder

**class** · size 0x1 (scan) · bases `CryptoPP::BaseN_Decoder`, `CryptoPP::Unflushable<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x1431263f8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::HexDecoder` · TD `0x143aa43b8` · 2 RTTI vftables, 51 slots · flags: rtti-only, nested-class, sdk, size-scan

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

### Vftable `0x1431263f8` · subobject +0x0 · 48 slots

COL `0x1432d7bf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d200` | `FUN_14232d200` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x142316810` | `CryptoPP::BaseN_Decoder::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x142317290` | `FUN_142317290` | - |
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

### Vftable `0x143126580` · subobject +0x8 · 3 slots

COL `0x1432d7cb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb88` | `FUN_14232bb88` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::HexEncoder

**class** · size 0x90 (scan) · bases `CryptoPP::SimpleProxyFilter`, `CryptoPP::ProxyFilter`, `CryptoPP::FilterWithBufferedInput`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x142d31010` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::HexEncoder` · TD `0x143a587b0` · 2 RTTI vftables, 59 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`SimpleProxyFilter` | 0 | -1 | 0 | 8 | 64 | - |
| 2 | `CryptoPP::`<br>`ProxyFilter` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `CryptoPP::`<br>`FilterWithBufferedInput` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 9 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d31010` · subobject +0x0 · 56 slots

COL `0x1432301b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fc50` | `HexEncoder::CryptoPP::~CryptoPP` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x140390cf0` | `CryptoPP::FilterWithBufferedInput::Put2` | - |
| 6 | `0x140390de0` | `CryptoPP::FilterWithBufferedInput::`<br>`PutModifiable2` | - |
| 7 | `0x142317480` | `CryptoPP::HexEncoder::IsolatedInitialize` | - |
| 8 | `0x1423133e0` | `CryptoPP::ProxyFilter::IsolatedFlush` | - |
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
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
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
| 47 | `0x140390830` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerivedAndReturnNewSizes` | - |
| 48 | `0x140390820` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerived` | - |
| 49 | `0x1403906a0` | `CryptoPP::SimpleProxyFilter::FirstPut` | - |
| 50 | `0x140390ba0` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPutSingle` | - |
| 51 | `0x1423142b0` | `CryptoPP::ProxyFilter::NextPutMultiple` | - |
| 52 | `0x142314140` | `CryptoPP::ProxyFilter::NextPutModifiable` | - |
| 53 | `0x1403909a0` | `CryptoPP::SimpleProxyFilter::LastPut` | - |
| 54 | `0x140390700` | `CryptoPP::FilterWithBufferedInput::`<br>`FlushDerived` | - |
| 55 | `0x140390b80` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPut` | - |

### Vftable `0x142d311d8` · subobject +0x8 · 3 slots

COL `0x143230280` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038f978` | `HexEncoder::CryptoPP::~CryptoPP` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::HMAC<class CryptoPP::SHA1>

**class** · size 0xf0 (scan) · bases `CryptoPP::MessageAuthenticationCodeImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>, class CryptoPP::HMAC<class CryptoPP::SHA1>>`, `CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>`, `CryptoPP::HMAC_Base`, `CryptoPP::VariableKeyLength<16, 0, 2147483647, 1, 4, 0>`, `CryptoPP::MessageAuthenticationCode`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::HashTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x143130428` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::HMAC<class CryptoPP::SHA1>` · TD `0x143aa8668` · 2 RTTI vftables, 34 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`MessageAuthenticationCodeImpl<`<br>`class CryptoPP::`<br>`HMAC_Base, class`<br>`CryptoPP::HMAC<`<br>`class CryptoPP::`<br>`SHA1>>` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`SimpleKeyingInterfaceImpl<`<br>`class CryptoPP::`<br>`HMAC_Base, class`<br>`CryptoPP::HMAC<`<br>`class CryptoPP::`<br>`SHA1>>, class`<br>`CryptoPP::HMAC<`<br>`class CryptoPP::`<br>`SHA1>>` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `CryptoPP::`<br>`SimpleKeyingInterfaceImpl<`<br>`class CryptoPP::`<br>`HMAC_Base, class`<br>`CryptoPP::HMAC<`<br>`class CryptoPP::`<br>`SHA1>>` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `CryptoPP::`<br>`HMAC_Base` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`VariableKeyLength<`<br>`16, 0, 2147483647,`<br>`1, 4, 0>` | 16 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::`<br>`MessageAuthenticationCode` | 0 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`HashTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 10 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143130428` · subobject +0x0 · 16 slots

COL `0x1432dcee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142375070` | `FUN_142375070` | - |
| 1 | `0x142378740` | `FUN_142378740` | - |
| 2 | `0x142378630` | `FUN_142378630` | - |
| 3 | `0x142376b80` | `FUN_142376b80` | - |
| 4 | `0x142378170` | `FUN_142378170` | - |
| 5 | `0x1403a9940` | `CryptoPP::SimpleKeyingInterface::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x142378470` | `FUN_142378470` | - |
| 8 | `0x142378480` | `FUN_142378480` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x1403aae20` | `CryptoPP::SimpleKeyingInterface::`<br>`Resynchronize` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x142377d30` | `FUN_142377d30` | - |
| 14 | `0x142390310` | `FUN_142390310` | - |
| 15 | `0x142375180` | `FUN_142375180` | - |

### Vftable `0x1431304b0` · subobject +0x8 · 18 slots

COL `0x1432dd178` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423749ec` | `FUN_1423749ec` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142375370` | `FUN_142375370` | - |
| 3 | `0x142390580` | `FUN_142390580` | - |
| 4 | `0x142335ad0` | `FUN_142335ad0` | - |
| 5 | `0x140390650` | `CryptoPP::HashTransformation::Final` | - |
| 6 | `0x1423901b0` | `FUN_1423901b0` | - |
| 7 | `0x142376dc0` | `FUN_142376dc0` | - |
| 8 | `0x142332aa0` | `FUN_142332aa0` | - |
| 9 | `0x1423788a0` | `FUN_1423788a0` | - |
| 10 | `0x142306c80` | `FUN_142306c80` | - |
| 11 | `0x1403901d0` | `CryptoPP::HashTransformation::`<br>`CalculateDigest` | - |
| 12 | `0x140391000` | `CryptoPP::HashTransformation::Verify` | - |
| 13 | `0x140391050` | `CryptoPP::HashTransformation::`<br>`VerifyDigest` | - |
| 14 | `0x1423901e0` | `FUN_1423901e0` | - |
| 15 | `0x140390220` | `CryptoPP::HashTransformation::`<br>`CalculateTruncatedDigest` | - |
| 16 | `0x1423085e0` | `CryptoPP::HashTransformation::`<br>`TruncatedVerify` | - |
| 17 | `0x1403910a0` | `CryptoPP::HashTransformation::`<br>`VerifyTruncatedDigest` | - |

## CryptoPP::HMAC_Base

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::HMAC_Base` · TD `0x143aa8208` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::InitializeInteger

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::InitializeInteger` · TD `0x143aa7af0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>` · TD `0x143a58b60` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>::InputRejected

**class** · size 0x40 (scan) · bases `CryptoPP::NotImplemented`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x142d33cd8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>::InputRejected` · TD `0x143a588e0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`NotImplemented` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d33cd8` · subobject +0x0 · 2 slots

COL `0x1432308f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8af0` | `InputRejected::InputRejecting::`<br>`~InputRejecting` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::InputRejecting<class CryptoPP::Filter>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::InputRejecting<class CryptoPP::Filter>` · TD `0x143a58c10` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::InputRejecting<class CryptoPP::Filter>::InputRejected

**class** · size 0x40 (scan) · bases `CryptoPP::NotImplemented`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x142d33cc0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::InputRejecting<class CryptoPP::Filter>::InputRejected` · TD `0x143a58880` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`NotImplemented` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d33cc0` · subobject +0x0 · 2 slots

COL `0x143230b60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8b30` | `InputRejected::InputRejecting::`<br>`~InputRejecting` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::Integer

**class** · size 0x28 (scan) · bases `CryptoPP::InitializeInteger`, `CryptoPP::ASN1Object` (RTTI) · namespace `CryptoPP` · vftable `0x14312d860` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Integer` · TD `0x143aa1ba8` · 1 RTTI vftables, 4 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InitializeInteger` | 8 | -1 | 0 | 0 | 77 | - |
| 2 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312d860` · subobject +0x0 · 4 slots

COL `0x1432db998` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14235d510` | `FUN_14235d510` | - |
| 1 | `0x14235e3f0` | `FUN_14235e3f0` | - |
| 2 | `0x1423657a0` | `FUN_1423657a0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |

## CryptoPP::Integer::DivideByZero

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::Integer` · vftable `0x14312d818` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Integer::DivideByZero` · TD `0x143aa7a48` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312d818` · subobject +0x0 · 2 slots

COL `0x1432dba98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14235d4d0` | `FUN_14235d4d0` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::Integer::OpenPGPDecodeErr

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::Integer` · vftable `0x14312d848` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Integer::OpenPGPDecodeErr` · TD `0x143aa7a10` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312d848` · subobject +0x0 · 2 slots

COL `0x1432dbba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14235d5d0` | `FUN_14235d5d0` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::Integer::RandomNumberNotFound

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::Integer` · vftable `0x14312d830` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Integer::RandomNumberNotFound` · TD `0x143aa79d0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312d830` · subobject +0x0 · 2 slots

COL `0x1432dbb20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14235d610` | `FUN_14235d610` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::InvalidArgument

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x142d30668` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::InvalidArgument` · TD `0x143a57df0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30668` · subobject +0x0 · 2 slots

COL `0x14322f240` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fc90` | `InvalidArgument::CryptoPP::~CryptoPP` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::InvalidCiphertext

**class** · size 0x40 (scan) · bases `CryptoPP::InvalidDataFormat`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x14311be90` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::InvalidCiphertext` · TD `0x143aa0d68` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InvalidDataFormat` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311be90` · subobject +0x0 · 2 slots

COL `0x1432d2610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142305360` | `FUN_142305360` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::InvalidDataFormat

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x14311be78` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::InvalidDataFormat` · TD `0x143aa0d30` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311be78` · subobject +0x0 · 2 slots

COL `0x1432d2588` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423053a0` | `FUN_1423053a0` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::InvalidKeyLength

**class** · size 0x40 (scan) · bases `CryptoPP::InvalidArgument`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x14311c028` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::InvalidKeyLength` · TD `0x143aa0de8` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InvalidArgument` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311c028` · subobject +0x0 · 2 slots

COL `0x1432d2730` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423053e0` | `FUN_1423053e0` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>` · TD `0x143a583c0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::IteratedHashBase<unsigned int, class CryptoPP::HashTransformation>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::IteratedHashBase<unsigned int, class CryptoPP::HashTransformation>` · TD `0x143a58130` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::IteratedHashWithStaticTransform<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, 20, class CryptoPP::SHA1, 0, 0>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::IteratedHashWithStaticTransform<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, 20, class CryptoPP::SHA1, 0, 0>` · TD `0x143a581b0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::IteratedHashWithStaticTransform<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, 32, class CryptoPP::SHA256, 32, 1>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::IteratedHashWithStaticTransform<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, 32, class CryptoPP::SHA256, 32, 1>` · TD `0x143aa3510` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::KDF2_RNG

**class** · size 0x28 (scan) · bases `CryptoPP::RandomNumberGenerator`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x14312d9a8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::KDF2_RNG` · TD `0x143aa7b80` · 1 RTTI vftables, 11 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`RandomNumberGenerator` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312d9a8` · subobject +0x0 · 11 slots

COL `0x1432dbc90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14235d570` | `FUN_14235d570` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x1403a96a0` | `CryptoPP::RandomNumberGenerator::`<br>`IncorporateEntropy` | - |
| 4 | `0x1403a8d90` | `CryptoPP::RandomNumberGenerator::`<br>`CanIncorporateEntropy` | - |
| 5 | `0x142306070` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateByte` | - |
| 6 | `0x142305f80` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateBit` | - |
| 7 | `0x142306380` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateWord32` | - |
| 8 | `0x142367030` | `FUN_142367030` | - |
| 9 | `0x142305e70` | `CryptoPP::RandomNumberGenerator::`<br>`DiscardBytes` | - |
| 10 | `0x1423060f0` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateIntoBufferedTransformation` | - |

## CryptoPP::KeyAgreementAlgorithm

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::KeyAgreementAlgorithm` · TD `0x143aa2840` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::MaskGeneratingFunction

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::MaskGeneratingFunction` · TD `0x143aa3348` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::MaurerRandomnessTest

**class** · size unknown · bases `CryptoPP::Bufferless<class CryptoPP::Sink>`, `CryptoPP::Sink`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x143131c30` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::MaurerRandomnessTest` · TD `0x143aab208` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::Sink>` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::Sink` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143131c30` · subobject +0x0 · 44 slots

COL `0x1432dee90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14238eb40` | `FUN_14238eb40` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x14238f020` | `FUN_14238f020` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1423069b0` | `FUN_1423069b0` | - |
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

### Vftable `0x143131d98` · subobject +0x8 · 3 slots

COL `0x1432def38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14238eb34` | `FUN_14238eb34` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::MessageAuthenticationCode

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::MessageAuthenticationCode` · TD `0x143aa80e0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::MessageAuthenticationCodeImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>

**class** · size 0x30 (scan) · bases `CryptoPP::AlgorithmImpl<class CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>, class CryptoPP::HMAC<class CryptoPP::SHA1>>`, `CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>`, `CryptoPP::HMAC_Base`, `CryptoPP::VariableKeyLength<16, 0, 2147483647, 1, 4, 0>`, `CryptoPP::MessageAuthenticationCode`, `CryptoPP::SimpleKeyingInterface`, `CryptoPP::HashTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x143130308` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::MessageAuthenticationCodeImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>` · TD `0x143aa86a0` · 2 RTTI vftables, 34 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AlgorithmImpl<class`<br>`CryptoPP::`<br>`SimpleKeyingInterfaceImpl<`<br>`class CryptoPP::`<br>`HMAC_Base, class`<br>`CryptoPP::HMAC<`<br>`class CryptoPP::`<br>`SHA1>>, class`<br>`CryptoPP::HMAC<`<br>`class CryptoPP::`<br>`SHA1>>` | 0 | -1 | 0 | 8 | 64 | - |
| 2 | `CryptoPP::`<br>`SimpleKeyingInterfaceImpl<`<br>`class CryptoPP::`<br>`HMAC_Base, class`<br>`CryptoPP::HMAC<`<br>`class CryptoPP::`<br>`SHA1>>` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `CryptoPP::HMAC_Base` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::`<br>`VariableKeyLength<`<br>`16, 0, 2147483647, 1,`<br>`4, 0>` | 16 | -1 | 0 | 0 | 64 | - |
| 5 | `CryptoPP::`<br>`MessageAuthenticationCode` | 0 | -1 | 0 | 4 | 64 | - |
| 6 | `CryptoPP::`<br>`SimpleKeyingInterface` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`HashTransformation` | 8 | -1 | 0 | 2 | 64 | - |
| 8 | `CryptoPP::Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 9 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143130308` · subobject +0x0 · 16 slots

COL `0x1432deba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423750b0` | `FUN_1423750b0` | - |
| 1 | `0x142378740` | `FUN_142378740` | - |
| 2 | `0x142378630` | `FUN_142378630` | - |
| 3 | `0x142376b80` | `FUN_142376b80` | - |
| 4 | `0x142378170` | `FUN_142378170` | - |
| 5 | `0x1403a9940` | `CryptoPP::SimpleKeyingInterface::`<br>`IsValidKeyLength` | - |
| 6 | `0x142307480` | `CryptoPP::SimpleKeyingInterface::SetKey` | - |
| 7 | `0x142378470` | `FUN_142378470` | - |
| 8 | `0x142378480` | `FUN_142378480` | - |
| 9 | `0x1403a9d50` | `CryptoPP::SimpleKeyingInterface::`<br>`MinIVLength` | - |
| 10 | `0x1403a9c80` | `CryptoPP::SimpleKeyingInterface::`<br>`MaxIVLength` | - |
| 11 | `0x1403aae20` | `CryptoPP::SimpleKeyingInterface::`<br>`Resynchronize` | - |
| 12 | `0x1423067a0` | `CryptoPP::SimpleKeyingInterface::`<br>`GetNextIV` | - |
| 13 | `0x142377d30` | `FUN_142377d30` | - |
| 14 | `0x142390310` | `FUN_142390310` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x143130390` · subobject +0x8 · 18 slots

COL `0x1432debd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423749f8` | `FUN_1423749f8` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142375350` | `FUN_142375350` | - |
| 3 | `0x142390580` | `FUN_142390580` | - |
| 4 | `0x142335ad0` | `FUN_142335ad0` | - |
| 5 | `0x140390650` | `CryptoPP::HashTransformation::Final` | - |
| 6 | `0x1423901b0` | `FUN_1423901b0` | - |
| 7 | `0x142376dc0` | `FUN_142376dc0` | - |
| 8 | `0x142332aa0` | `FUN_142332aa0` | - |
| 9 | `0x1423788a0` | `FUN_1423788a0` | - |
| 10 | `0x142306c80` | `FUN_142306c80` | - |
| 11 | `0x1403901d0` | `CryptoPP::HashTransformation::`<br>`CalculateDigest` | - |
| 12 | `0x140391000` | `CryptoPP::HashTransformation::Verify` | - |
| 13 | `0x140391050` | `CryptoPP::HashTransformation::`<br>`VerifyDigest` | - |
| 14 | `0x1423901e0` | `FUN_1423901e0` | - |
| 15 | `0x140390220` | `CryptoPP::HashTransformation::`<br>`CalculateTruncatedDigest` | - |
| 16 | `0x1423085e0` | `CryptoPP::HashTransformation::`<br>`TruncatedVerify` | - |
| 17 | `0x1403910a0` | `CryptoPP::HashTransformation::`<br>`VerifyTruncatedDigest` | - |

## CryptoPP::MessageQueue

**class** · size 0xc0 (scan) · bases `CryptoPP::AutoSignaling<class CryptoPP::BufferedTransformation>`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x14312c628` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::MessageQueue` · TD `0x143aa7920` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AutoSignaling<class`<br>`CryptoPP::`<br>`BufferedTransformation>` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312c628` · subobject +0x0 · 44 slots

COL `0x1432db758` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142355c20` | `FUN_142355c20` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1423567d0` | `FUN_1423567d0` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x142356410` | `FUN_142356410` | - |
| 8 | `0x142356400` | `FUN_142356400` | - |
| 9 | `0x1423565a0` | `FUN_1423565a0` | - |
| 10 | `0x142306990` | `CryptoPP::BufferedTransformation::`<br>`Initialize` | - |
| 11 | `0x142305f70` | `CryptoPP::BufferedTransformation::Flush` | - |
| 12 | `0x142306a90` | `CryptoPP::BufferedTransformation::`<br>`MessageSeriesEnd` | - |
| 13 | `0x1423569b0` | `FUN_1423569b0` | - |
| 14 | `0x142356270` | `FUN_142356270` | - |
| 15 | `0x142356700` | `FUN_142356700` | - |
| 16 | `0x142355ca0` | `FUN_142355ca0` | - |
| 17 | `0x142306490` | `CryptoPP::BufferedTransformation::Get` | - |
| 18 | `0x142306430` | `CryptoPP::BufferedTransformation::Get` | - |
| 19 | `0x142306d00` | `CryptoPP::BufferedTransformation::Peek` | - |
| 20 | `0x142306ca0` | `CryptoPP::BufferedTransformation::Peek` | - |
| 21 | `0x1423078d0` | `CryptoPP::BufferedTransformation::Skip` | - |
| 22 | `0x142356a10` | `FUN_142356a10` | - |
| 23 | `0x142356750` | `FUN_142356750` | - |
| 24 | `0x142305740` | `CryptoPP::BufferedTransformation::`<br>`AnyMessages` | - |
| 25 | `0x142356280` | `FUN_142356280` | - |
| 26 | `0x1423079c0` | `CryptoPP::BufferedTransformation::`<br>`SkipMessages` | - |
| 27 | `0x142307950` | `CryptoPP::BufferedTransformation::`<br>`SkipAll` | - |
| 28 | `0x140390790` | `CryptoPP::BufferedTransformation::`<br>`GetNextMessageSeries` | - |
| 29 | `0x142356760` | `FUN_142356760` | - |
| 30 | `0x142356740` | `FUN_142356740` | - |
| 31 | `0x142356a20` | `FUN_142356a20` | - |
| 32 | `0x1423561f0` | `FUN_1423561f0` | - |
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

### Vftable `0x14312c790` · subobject +0x8 · 3 slots

COL `0x1432db868` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142355c08` | `FUN_142355c08` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::ModePolicyCommonTemplate<struct CryptoPP::AdditiveCipherAbstractPolicy>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ModePolicyCommonTemplate<struct CryptoPP::AdditiveCipherAbstractPolicy>` · TD `0x143a59170` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ModExpPrecomputation

**class** · size unknown · bases `CryptoPP::DL_GroupPrecomputation<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x143124fb8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ModExpPrecomputation` · TD `0x143aa34b0` · 1 RTTI vftables, 6 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupPrecomputation<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124fb8` · subobject +0x0 · 6 slots

COL `0x1432d5b80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142341f50` | `FUN_142341f50` | - |
| 1 | `0x1423356b0` | `FUN_1423356b0` | - |
| 2 | `0x142335a90` | `FUN_142335a90` | - |
| 3 | `0x142339f50` | `FUN_142339f50` | - |
| 4 | `0x142332330` | `FUN_142332330` | - |
| 5 | `0x142335e70` | `FUN_142335e70` | - |

## CryptoPP::ModularArithmetic

**class** · size 0x90 (scan) · bases `CryptoPP::AbstractRing<class CryptoPP::Integer>`, `CryptoPP::AbstractGroup<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x143124748` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ModularArithmetic` · TD `0x143aa2e58` · 1 RTTI vftables, 27 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AbstractRing<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124748` · subobject +0x0 · 27 slots

COL `0x1432d4d10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d2c0` | `FUN_14232d2c0` | - |
| 1 | `0x142336820` | `FUN_142336820` | - |
| 2 | `0x14233ea00` | `FUN_14233ea00` | - |
| 3 | `0x14235d8a0` | `FUN_14235d8a0` | - |
| 4 | `0x142368760` | `FUN_142368760` | - |
| 5 | `0x142340250` | `FUN_142340250` | - |
| 6 | `0x142336640` | `FUN_142336640` | - |
| 7 | `0x14236cbe0` | `FUN_14236cbe0` | - |
| 8 | `0x14235d6e0` | `FUN_14235d6e0` | - |
| 9 | `0x14236bad0` | `FUN_14236bad0` | - |
| 10 | `0x142347460` | `FUN_142347460` | - |
| 11 | `0x142334200` | `FUN_142334200` | - |
| 12 | `0x14234a7c0` | `FUN_14234a7c0` | - |
| 13 | `0x142340550` | `FUN_142340550` | - |
| 14 | `0x142341870` | `FUN_142341870` | - |
| 15 | `0x142341db0` | `FUN_142341db0` | - |
| 16 | `0x142341c80` | `FUN_142341c80` | - |
| 17 | `0x14234b650` | `FUN_14234b650` | - |
| 18 | `0x142336520` | `FUN_142336520` | - |
| 19 | `0x142336880` | `FUN_142336880` | - |
| 20 | `0x1423653d0` | `FUN_1423653d0` | - |
| 21 | `0x14236c240` | `FUN_14236c240` | - |
| 22 | `0x142341830` | `FUN_142341830` | - |
| 23 | `0x142334f80` | `FUN_142334f80` | - |
| 24 | `0x142340390` | `FUN_142340390` | - |
| 25 | `0x1423356d0` | `FUN_1423356d0` | - |
| 26 | `0x142335ab0` | `FUN_142335ab0` | - |

## CryptoPP::MontgomeryRepresentation

**class** · size 0xd0 (scan) · bases `CryptoPP::ModularArithmetic`, `CryptoPP::AbstractRing<class CryptoPP::Integer>`, `CryptoPP::AbstractGroup<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x143124828` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::MontgomeryRepresentation` · TD `0x143aa2f28` · 1 RTTI vftables, 27 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`ModularArithmetic` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::`<br>`AbstractRing<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124828` · subobject +0x0 · 27 slots

COL `0x1432d4e40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d300` | `FUN_14232d300` | - |
| 1 | `0x142336820` | `FUN_142336820` | - |
| 2 | `0x14233ea00` | `FUN_14233ea00` | - |
| 3 | `0x14235d8a0` | `FUN_14235d8a0` | - |
| 4 | `0x142368760` | `FUN_142368760` | - |
| 5 | `0x142340250` | `FUN_142340250` | - |
| 6 | `0x142336640` | `FUN_142336640` | - |
| 7 | `0x14236cbe0` | `FUN_14236cbe0` | - |
| 8 | `0x14235d6e0` | `FUN_14235d6e0` | - |
| 9 | `0x14236bad0` | `FUN_14236bad0` | - |
| 10 | `0x142347460` | `FUN_142347460` | - |
| 11 | `0x142334200` | `FUN_142334200` | - |
| 12 | `0x14234a7c0` | `FUN_14234a7c0` | - |
| 13 | `0x142340550` | `FUN_142340550` | - |
| 14 | `0x142341880` | `FUN_142341880` | - |
| 15 | `0x142369c90` | `FUN_142369c90` | - |
| 16 | `0x142369910` | `FUN_142369910` | - |
| 17 | `0x14236c550` | `FUN_14236c550` | - |
| 18 | `0x142336520` | `FUN_142336520` | - |
| 19 | `0x142336880` | `FUN_142336880` | - |
| 20 | `0x142333210` | `FUN_142333210` | - |
| 21 | `0x1423498a0` | `FUN_1423498a0` | - |
| 22 | `0x142341830` | `FUN_142341830` | - |
| 23 | `0x142334fc0` | `FUN_142334fc0` | - |
| 24 | `0x1423403a0` | `FUN_1423403a0` | - |
| 25 | `0x142335700` | `FUN_142335700` | - |
| 26 | `0x1423656c0` | `FUN_1423656c0` | - |

## CryptoPP::NameValuePairs

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::NameValuePairs` · TD `0x143aa0cc8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::NameValuePairs::ValueTypeMismatch

**class** · size 0x50 (scan) · bases `CryptoPP::InvalidArgument`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::NameValuePairs` · vftable `0x142d306b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::NameValuePairs::ValueTypeMismatch` · TD `0x143a57db0` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InvalidArgument` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d306b0` · subobject +0x0 · 2 slots

COL `0x14322f3d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fdd0` | `ValueTypeMismatch::NameValuePairs::`<br>`CryptoPP::~CryptoPP` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::NonblockingRng

**class** · size unknown · bases `CryptoPP::RandomNumberGenerator`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x143131f68` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::NonblockingRng` · TD `0x143aab270` · 1 RTTI vftables, 11 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`RandomNumberGenerator` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143131f68` · subobject +0x0 · 11 slots

COL `0x1432defe8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14238fcf0` | `FUN_14238fcf0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x1403a96a0` | `CryptoPP::RandomNumberGenerator::`<br>`IncorporateEntropy` | - |
| 4 | `0x1403a8d90` | `CryptoPP::RandomNumberGenerator::`<br>`CanIncorporateEntropy` | - |
| 5 | `0x142306070` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateByte` | - |
| 6 | `0x142305f80` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateBit` | - |
| 7 | `0x142306380` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateWord32` | - |
| 8 | `0x14238fd60` | `FUN_14238fd60` | - |
| 9 | `0x142305e70` | `CryptoPP::RandomNumberGenerator::`<br>`DiscardBytes` | - |
| 10 | `0x1423060f0` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateIntoBufferedTransformation` | - |

## CryptoPP::NotCopyable

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::NotCopyable` · TD `0x143a585d0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::NotImplemented

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x142d30680` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::NotImplemented` · TD `0x143a57e50` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30680` · subobject +0x0 · 2 slots

COL `0x14322f2c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fcd0` | `NotImplemented::CryptoPP::~CryptoPP` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::NullNameValuePairs

**class** · size unknown · bases `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14311b768` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::NullNameValuePairs` · TD `0x143aa0cf8` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`NameValuePairs` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311b768` · subobject +0x0 · 2 slots

COL `0x1432d2508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142303be0` | `FUN_142303be0` | - |
| 1 | `0x142303bd0` | `FUN_142303bd0` | - |

## CryptoPP::NullStore

**class** · size unknown · bases `CryptoPP::Store`, `CryptoPP::AutoSignaling<class CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>>`, `CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x143130f90` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::NullStore` · TD `0x143aab1b0` · 2 RTTI vftables, 48 slots · flags: rtti-only, nested-class, sdk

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

### Vftable `0x143130f90` · subobject +0x0 · 45 slots

COL `0x1432ded18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423811f0` | `FUN_1423811f0` | - |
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
| 15 | `0x142381fe0` | `FUN_142381fe0` | - |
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
| 31 | `0x1423159f0` | `FUN_1423159f0` | - |
| 32 | `0x1423124d0` | `FUN_1423124d0` | - |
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
| 44 | `0x142382130` | `FUN_142382130` | - |

### Vftable `0x143131100` · subobject +0x8 · 3 slots

COL `0x1432dedd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423811dc` | `FUN_1423811dc` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::ObjectHolder<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ObjectHolder<class CryptoPP::BlockCipherFinal<0, class CryptoPP::Rijndael::Enc>>` · TD `0x143a59650` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ObjectHolder<class CryptoPP::SHA1>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ObjectHolder<class CryptoPP::SHA1>` · TD `0x143aa7740` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ObjectHolder<class CryptoPP::SHA256>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ObjectHolder<class CryptoPP::SHA256>` · TD `0x143aa77d0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::OS_RNG_Err

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x143131f50` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::OS_RNG_Err` · TD `0x143aab240` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143131f50` · subobject +0x0 · 2 slots

COL `0x1432def60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14238fd20` | `FUN_14238fd20` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::OutputProxy

**class** · size unknown · bases `CryptoPP::CustomSignalPropagation<class CryptoPP::Sink>`, `CryptoPP::CustomFlushPropagation<class CryptoPP::Sink>`, `CryptoPP::Sink`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x14311e638` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::OutputProxy` · TD `0x143aa1540` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`CustomSignalPropagation<`<br>`class CryptoPP::`<br>`Sink>` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::`<br>`CustomFlushPropagation<`<br>`class CryptoPP::`<br>`Sink>` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::Sink` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311e638` · subobject +0x0 · 44 slots

COL `0x1432d37b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311840` | `FUN_142311840` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x142312650` | `FUN_142312650` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1423149b0` | `FUN_1423149b0` | - |
| 6 | `0x1423155d0` | `FUN_1423155d0` | - |
| 7 | `0x142313400` | `FUN_142313400` | - |
| 8 | `0x142313340` | `FUN_142313340` | - |
| 9 | `0x140390990` | `CryptoPP::BufferedTransformation::`<br>`IsolatedMessageSeriesEnd` | - |
| 10 | `0x142312d10` | `FUN_142312d10` | - |
| 11 | `0x142312970` | `FUN_142312970` | - |
| 12 | `0x142314020` | `FUN_142314020` | - |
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
| 33 | `0x142311f60` | `FUN_142311f60` | - |
| 34 | `0x1423122c0` | `FUN_1423122c0` | - |
| 35 | `0x142312340` | `FUN_142312340` | - |
| 36 | `0x142311fa0` | `FUN_142311fa0` | - |
| 37 | `0x142312010` | `FUN_142312010` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390160` | `CryptoPP::BufferedTransformation::`<br>`Attachable` | - |
| 40 | `0x140390190` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 41 | `0x140390180` | `CryptoPP::BufferedTransformation::`<br>`AttachedTransformation` | - |
| 42 | `0x1403905b0` | `CryptoPP::BufferedTransformation::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |

### Vftable `0x14311e7a0` · subobject +0x8 · 3 slots

COL `0x1432d3870` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423114b8` | `FUN_1423114b8` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::P1363_MGF1

**class** · size unknown · bases `CryptoPP::MaskGeneratingFunction` (RTTI) · namespace `CryptoPP` · vftable `0x143124e98` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::P1363_MGF1` · TD `0x143aa3380` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`MaskGeneratingFunction` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124e98` · subobject +0x0 · 2 slots

COL `0x1432d5900` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d3f0` | `FUN_14232d3f0` | - |
| 1 | `0x1423376f0` | `FUN_1423376f0` | - |

## CryptoPP::PK_CryptoSystem

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_CryptoSystem` · TD `0x143aa7d28` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PK_Decryptor

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_Decryptor` · TD `0x143aa8150` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PK_DefaultDecryptionFilter

**class** · size 0x1 (scan) · bases `CryptoPP::Unflushable<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x14311c8c8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_DefaultDecryptionFilter` · TD `0x143aa0f30` · 2 RTTI vftables, 51 slots · flags: rtti-only, nested-class, sdk, size-scan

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

### Vftable `0x14311c8c8` · subobject +0x0 · 48 slots

COL `0x1432d2b58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142305460` | `FUN_142305460` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x142306fc0` | `FUN_142306fc0` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1423069b0` | `FUN_1423069b0` | - |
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

### Vftable `0x14311ca50` · subobject +0x8 · 3 slots

COL `0x1432d2c10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423052b0` | `FUN_1423052b0` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::PK_DefaultEncryptionFilter

**class** · size 0x1 (scan) · bases `CryptoPP::Unflushable<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x14311c6f0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_DefaultEncryptionFilter` · TD `0x143aa0ef0` · 2 RTTI vftables, 51 slots · flags: rtti-only, nested-class, sdk, size-scan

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

### Vftable `0x14311c6f0` · subobject +0x0 · 48 slots

COL `0x1432d2a78` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423054f0` | `FUN_1423054f0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1423071b0` | `FUN_1423071b0` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1423069b0` | `FUN_1423069b0` | - |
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

### Vftable `0x14311c878` · subobject +0x8 · 3 slots

COL `0x1432d2b30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423052bc` | `FUN_1423052bc` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::PK_DeterministicSignatureMessageEncodingMethod

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_DeterministicSignatureMessageEncodingMethod` · TD `0x143aa3270` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PK_Encryptor

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_Encryptor` · TD `0x143aa8120` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PK_MessageAccumulator

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_MessageAccumulator` · TD `0x143aa28b0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PK_MessageAccumulatorBase

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_MessageAccumulatorBase` · TD `0x143aa3308` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PK_MessageAccumulatorImpl<class CryptoPP::SHA1>

**class** · size 0x180 (scan) · bases `CryptoPP::PK_MessageAccumulatorBase`, `CryptoPP::PK_MessageAccumulator`, `CryptoPP::HashTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::ObjectHolder<class CryptoPP::SHA1>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b8c8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_MessageAccumulatorImpl<class CryptoPP::SHA1>` · TD `0x143aa76f0` · 1 RTTI vftables, 19 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PK_MessageAccumulatorBase` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `CryptoPP::`<br>`PK_MessageAccumulator` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CryptoPP::`<br>`HashTransformation` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::`<br>`ObjectHolder<class`<br>`CryptoPP::SHA1>` | 192 | -1 | 0 | 0 | 77 | - |

### Vftable `0x14312b8c8` · subobject +0x0 · 19 slots

COL `0x1432db2f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cdc0` | `FUN_14232cdc0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x14234cd50` | `FUN_14234cd50` | - |
| 4 | `0x142335ad0` | `FUN_142335ad0` | - |
| 5 | `0x140390650` | `CryptoPP::HashTransformation::Final` | - |
| 6 | `0x142346690` | `FUN_142346690` | - |
| 7 | `0x142336350` | `FUN_142336350` | - |
| 8 | `0x142332aa0` | `FUN_142332aa0` | - |
| 9 | `0x142342ab0` | `FUN_142342ab0` | - |
| 10 | `0x142306c80` | `FUN_142306c80` | - |
| 11 | `0x1403901d0` | `CryptoPP::HashTransformation::`<br>`CalculateDigest` | - |
| 12 | `0x140391000` | `CryptoPP::HashTransformation::Verify` | - |
| 13 | `0x140391050` | `CryptoPP::HashTransformation::`<br>`VerifyDigest` | - |
| 14 | `0x14234c790` | `FUN_14234c790` | - |
| 15 | `0x140390220` | `CryptoPP::HashTransformation::`<br>`CalculateTruncatedDigest` | - |
| 16 | `0x1423085e0` | `CryptoPP::HashTransformation::`<br>`TruncatedVerify` | - |
| 17 | `0x1403910a0` | `CryptoPP::HashTransformation::`<br>`VerifyTruncatedDigest` | - |
| 18 | `0x14232d630` | `FUN_14232d630` | - |

## CryptoPP::PK_MessageAccumulatorImpl<class CryptoPP::SHA256>

**class** · size 0x188 (scan) · bases `CryptoPP::PK_MessageAccumulatorBase`, `CryptoPP::PK_MessageAccumulator`, `CryptoPP::HashTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::ObjectHolder<class CryptoPP::SHA256>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b968` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_MessageAccumulatorImpl<class CryptoPP::SHA256>` · TD `0x143aa7780` · 1 RTTI vftables, 19 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PK_MessageAccumulatorBase` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `CryptoPP::`<br>`PK_MessageAccumulator` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CryptoPP::`<br>`HashTransformation` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::`<br>`ObjectHolder<class`<br>`CryptoPP::SHA256>` | 192 | -1 | 0 | 0 | 77 | - |

### Vftable `0x14312b968` · subobject +0x0 · 19 slots

COL `0x1432db410` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ce40` | `FUN_14232ce40` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x14234cd50` | `FUN_14234cd50` | - |
| 4 | `0x142335ad0` | `FUN_142335ad0` | - |
| 5 | `0x140390650` | `CryptoPP::HashTransformation::Final` | - |
| 6 | `0x142346690` | `FUN_142346690` | - |
| 7 | `0x142336350` | `FUN_142336350` | - |
| 8 | `0x142332aa0` | `FUN_142332aa0` | - |
| 9 | `0x142342ab0` | `FUN_142342ab0` | - |
| 10 | `0x142306c80` | `FUN_142306c80` | - |
| 11 | `0x1403901d0` | `CryptoPP::HashTransformation::`<br>`CalculateDigest` | - |
| 12 | `0x140391000` | `CryptoPP::HashTransformation::Verify` | - |
| 13 | `0x140391050` | `CryptoPP::HashTransformation::`<br>`VerifyDigest` | - |
| 14 | `0x14234c790` | `FUN_14234c790` | - |
| 15 | `0x140390220` | `CryptoPP::HashTransformation::`<br>`CalculateTruncatedDigest` | - |
| 16 | `0x1423085e0` | `CryptoPP::HashTransformation::`<br>`TruncatedVerify` | - |
| 17 | `0x1403910a0` | `CryptoPP::HashTransformation::`<br>`VerifyTruncatedDigest` | - |
| 18 | `0x14232d640` | `FUN_14232d640` | - |

## CryptoPP::PK_SignatureMessageEncodingMethod

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_SignatureMessageEncodingMethod` · TD `0x143aa3220` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PK_SignatureScheme

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_SignatureScheme` · TD `0x143aa2878` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PK_SignatureScheme::InvalidKeyLength

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::PK_SignatureScheme` · vftable `0x14312e3d8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_SignatureScheme::InvalidKeyLength` · TD `0x143aa7c70` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312e3d8` · subobject +0x0 · 2 slots

COL `0x1432dbed0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142370890` | `FUN_142370890` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::PK_SignatureScheme::KeyTooShort

**class** · size 0x40 (scan) · bases `CryptoPP::PK_SignatureScheme::InvalidKeyLength`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::PK_SignatureScheme` · vftable `0x14312e3f0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_SignatureScheme::KeyTooShort` · TD `0x143aa7cb8` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PK_SignatureScheme:`<br>`:InvalidKeyLength` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312e3f0` · subobject +0x0 · 2 slots

COL `0x1432dbf58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423708d0` | `FUN_1423708d0` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::PK_Signer

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_Signer` · TD `0x143aa28e8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PK_Verifier

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PK_Verifier` · TD `0x143aa2918` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PKCS8PrivateKey

**class** · size 0x70 (scan) · bases `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143124d18` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PKCS8PrivateKey` · TD `0x143aa31a0` · 3 RTTI vftables, 23 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`PrivateKey` | 8 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 5 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 6 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x143124d18` · subobject +0x0 · 11 slots

COL `0x1432d5500` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d420` | `FUN_14232d420` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x1423322b0` | `FUN_1423322b0` | - |
| 6 | `0x142335e10` | `FUN_142335e10` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x143124d78` · subobject +0x8 · 1 slots

COL `0x1432d56c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423394d0` | `FUN_1423394d0` | - |

### Vftable `0x143124d88` · subobject +0x68 · 11 slots

COL `0x1432d56e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb94` | `FUN_14232bb94` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346aa4` | `FUN_142346aa4` | - |
| 6 | `0x142340694` | `FUN_142340694` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::PolynomialMod2::DivideByZero

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::PolynomialMod2` · vftable `0x143130c18` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PolynomialMod2::DivideByZero` · TD `0x143aab148` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143130c18` · subobject +0x0 · 2 slots

COL `0x1432debf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14237c600` | `FUN_14237c600` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::PrivateKey

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PrivateKey` · TD `0x143aa2738` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PrivateKeyAlgorithm

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PrivateKeyAlgorithm` · TD `0x143aa2808` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::ProxyFilter

**class** · size 0x90 (scan) · bases `CryptoPP::FilterWithBufferedInput`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x14311e7c0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::ProxyFilter` · TD `0x143a58678` · 2 RTTI vftables, 59 slots · flags: rtti-only, nested-class, sdk, size-scan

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

### Vftable `0x14311e7c0` · subobject +0x0 · 56 slots

COL `0x1432d3898` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142311870` | `FUN_142311870` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x140390cf0` | `CryptoPP::FilterWithBufferedInput::Put2` | - |
| 6 | `0x140390de0` | `CryptoPP::FilterWithBufferedInput::`<br>`PutModifiable2` | - |
| 7 | `0x142313520` | `CryptoPP::FilterWithBufferedInput::`<br>`IsolatedInitialize` | - |
| 8 | `0x1423133e0` | `CryptoPP::ProxyFilter::IsolatedFlush` | - |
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
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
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
| 47 | `0x140390830` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerivedAndReturnNewSizes` | - |
| 48 | `0x140390820` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerived` | - |
| 49 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 50 | `0x140390ba0` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPutSingle` | - |
| 51 | `0x1423142b0` | `CryptoPP::ProxyFilter::NextPutMultiple` | - |
| 52 | `0x142314140` | `CryptoPP::ProxyFilter::NextPutModifiable` | - |
| 53 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 54 | `0x140390700` | `CryptoPP::FilterWithBufferedInput::`<br>`FlushDerived` | - |
| 55 | `0x140390b80` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPut` | - |

### Vftable `0x14311e988` · subobject +0x8 · 3 slots

COL `0x1432d38c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423114c4` | `FUN_1423114c4` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::PublicKey

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PublicKey` · TD `0x143aa2708` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::PublicKeyAlgorithm

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::PublicKeyAlgorithm` · TD `0x143aa27d0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::QuotientRing<class CryptoPP::EuclideanDomainOf<class CryptoPP::PolynomialMod2>>

**class** · size 0x78 (scan) · bases `CryptoPP::AbstractRing<class CryptoPP::PolynomialMod2>`, `CryptoPP::AbstractGroup<class CryptoPP::PolynomialMod2>` (RTTI) · namespace `CryptoPP` · vftable `0x143125eb8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::QuotientRing<class CryptoPP::EuclideanDomainOf<class CryptoPP::PolynomialMod2>>` · TD `0x143aa3e10` · 1 RTTI vftables, 23 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`AbstractRing<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::`<br>`AbstractGroup<class`<br>`CryptoPP::`<br>`PolynomialMod2>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143125eb8` · subobject +0x0 · 23 slots

COL `0x1432d7590` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ced0` | `FUN_14232ced0` | - |
| 1 | `0x142336780` | `FUN_142336780` | - |
| 2 | `0x14233e9f0` | `FUN_14233e9f0` | - |
| 3 | `0x14232d970` | `FUN_14232d970` | - |
| 4 | `0x142340200` | `FUN_142340200` | - |
| 5 | `0x142340260` | `FUN_142340260` | - |
| 6 | `0x142336630` | `FUN_142336630` | - |
| 7 | `0x14234c5e0` | `FUN_14234c5e0` | - |
| 8 | `0x14232d890` | `FUN_14232d890` | - |
| 9 | `0x142345de0` | `FUN_142345de0` | - |
| 10 | `0x1423474e0` | `FUN_1423474e0` | - |
| 11 | `0x142334650` | `FUN_142334650` | - |
| 12 | `0x14234ae90` | `FUN_14234ae90` | - |
| 13 | `0x1423404f0` | `FUN_1423404f0` | - |
| 14 | `0x142341860` | `FUN_142341860` | - |
| 15 | `0x142341d60` | `FUN_142341d60` | - |
| 16 | `0x1423419b0` | `FUN_1423419b0` | - |
| 17 | `0x14234b600` | `FUN_14234b600` | - |
| 18 | `0x142336430` | `FUN_142336430` | - |
| 19 | `0x142336900` | `FUN_142336900` | - |
| 20 | `0x142332b20` | `FUN_142332b20` | - |
| 21 | `0x142349830` | `FUN_142349830` | - |
| 22 | `0x142341840` | `FUN_142341840` | - |

## CryptoPP::RandomNumberGenerator

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::RandomNumberGenerator` · TD `0x143a58988` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::RandomPool

**class** · size unknown · bases `CryptoPP::RandomNumberGenerator`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x1431320d8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::RandomPool` · TD `0x143aab2a0` · 1 RTTI vftables, 11 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`RandomNumberGenerator` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`NotCopyable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431320d8` · subobject +0x0 · 11 slots

COL `0x1432df078` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142390920` | `FUN_142390920` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x142390ab0` | `FUN_142390ab0` | - |
| 4 | `0x1423909a0` | `FUN_1423909a0` | - |
| 5 | `0x142306070` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateByte` | - |
| 6 | `0x142305f80` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateBit` | - |
| 7 | `0x142306380` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateWord32` | - |
| 8 | `0x142306000` | `FUN_142306000` | - |
| 9 | `0x142305e70` | `CryptoPP::RandomNumberGenerator::`<br>`DiscardBytes` | - |
| 10 | `0x1423909b0` | `FUN_1423909b0` | - |

## CryptoPP::Rijndael::Base

**class** · size unknown · namespace `CryptoPP::Rijndael` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Rijndael::Base` · TD `0x143a58cd8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Rijndael::Enc

**class** · size unknown · namespace `CryptoPP::Rijndael` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Rijndael::Enc` · TD `0x143a58fa0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Rijndael_Info

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Rijndael_Info` · TD `0x143a58ee8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::SelfTestFailure

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x14311c3e8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SelfTestFailure` · TD `0x143aa0e18` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311c3e8` · subobject +0x0 · 2 slots

COL `0x1432d2960` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142305580` | `FUN_142305580` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::SHA1

**class** · size 0xc0 (scan) · bases `CryptoPP::IteratedHashWithStaticTransform<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, 20, class CryptoPP::SHA1, 0, 0>`, `CryptoPP::ClonableImpl<class CryptoPP::SHA1, class CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA1>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA1>`, `CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>`, `CryptoPP::IteratedHashBase<unsigned int, class CryptoPP::HashTransformation>`, `CryptoPP::HashTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x142d30778` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SHA1` · TD `0x143a58188` · 1 RTTI vftables, 24 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`IteratedHashWithStaticTransform<`<br>`unsigned int, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`ByteOrder, 1>, 64,`<br>`20, class CryptoPP::`<br>`SHA1, 0, 0>` | 0 | -1 | 0 | 7 | 64 | - |
| 2 | `CryptoPP::`<br>`ClonableImpl<class`<br>`CryptoPP::SHA1,`<br>`class CryptoPP::`<br>`AlgorithmImpl<class`<br>`CryptoPP::`<br>`IteratedHash<`<br>`unsigned int, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`ByteOrder, 1>, 64,`<br>`class CryptoPP::`<br>`HashTransformation>`<br>`, class CryptoPP::`<br>`SHA1>>` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<class`<br>`CryptoPP::`<br>`IteratedHash<`<br>`unsigned int, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`ByteOrder, 1>, 64,`<br>`class CryptoPP::`<br>`HashTransformation>`<br>`, class CryptoPP::`<br>`SHA1>` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `CryptoPP::`<br>`IteratedHash<`<br>`unsigned int, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`ByteOrder, 1>, 64,`<br>`class CryptoPP::`<br>`HashTransformation>` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `CryptoPP::`<br>`IteratedHashBase<`<br>`unsigned int, class`<br>`CryptoPP::`<br>`HashTransformation>` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `CryptoPP::`<br>`HashTransformation` | 0 | -1 | 0 | 2 | 64 | - |
| 7 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 8 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30778` · subobject +0x0 · 24 slots

COL `0x14322f618` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fd50` | `SHA1::CryptoPP::~CryptoPP` | - |
| 1 | `0x140390470` | `ClonableImpl::Clone` | - |
| 2 | `0x14038fe10` | `AlgorithmImpl::AlgorithmName` | - |
| 3 | `0x14230b300` | `IteratedHashBase::Update` | - |
| 4 | `0x142309ec0` | `IteratedHashBase::CreateUpdateSpace` | - |
| 5 | `0x140390650` | `CryptoPP::HashTransformation::Final` | - |
| 6 | `0x14230ab80` | `IteratedHashBase::Restart` | - |
| 7 | `0x140390640` | `IteratedHashWithStaticTransform::`<br>`DigestSize` | - |
| 8 | `0x1403901c0` | `IteratedHash::BlockSize` | - |
| 9 | `0x140390bf0` | `IteratedHashBase::OptimalBlockSize` | - |
| 10 | `0x140390c10` | `IteratedHashBase::OptimalDataAlignment` | - |
| 11 | `0x1403901d0` | `CryptoPP::HashTransformation::`<br>`CalculateDigest` | - |
| 12 | `0x140391000` | `CryptoPP::HashTransformation::Verify` | - |
| 13 | `0x140391050` | `CryptoPP::HashTransformation::`<br>`VerifyDigest` | - |
| 14 | `0x14230abf0` | `IteratedHashBase::TruncatedFinal` | - |
| 15 | `0x140390220` | `CryptoPP::HashTransformation::`<br>`CalculateTruncatedDigest` | - |
| 16 | `0x1423085e0` | `CryptoPP::HashTransformation::`<br>`TruncatedVerify` | - |
| 17 | `0x1403910a0` | `CryptoPP::HashTransformation::`<br>`VerifyTruncatedDigest` | - |
| 18 | `0x1403907f0` | `IteratedHashWithStaticTransform::Init` | - |
| 19 | `0x140390770` | `IteratedHash::GetByteOrder` | - |
| 20 | `0x1403907b0` | `IteratedHashWithStaticTransform::`<br>`HashEndianCorrectedBlock` | - |
| 21 | `0x14230a1c0` | `IteratedHashBase::HashMultipleBlocks` | - |
| 22 | `0x140390590` | `IteratedHash::DataBuf` | - |
| 23 | `0x140390e70` | `IteratedHashWithStaticTransform::StateBuf` | - |

## CryptoPP::SHA256

**class** · size unknown · bases `CryptoPP::IteratedHashWithStaticTransform<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, 32, class CryptoPP::SHA256, 32, 1>`, `CryptoPP::ClonableImpl<class CryptoPP::SHA256, class CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA256>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>, class CryptoPP::SHA256>`, `CryptoPP::IteratedHash<unsigned int, struct CryptoPP::EnumToType<enum CryptoPP::ByteOrder, 1>, 64, class CryptoPP::HashTransformation>`, `CryptoPP::IteratedHashBase<unsigned int, class CryptoPP::HashTransformation>`, `CryptoPP::HashTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x143124ff8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SHA256` · TD `0x143aa34e8` · 1 RTTI vftables, 24 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`IteratedHashWithStaticTransform<`<br>`unsigned int, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`ByteOrder, 1>, 64,`<br>`32, class CryptoPP::`<br>`SHA256, 32, 1>` | 0 | -1 | 0 | 7 | 64 | - |
| 2 | `CryptoPP::`<br>`ClonableImpl<class`<br>`CryptoPP::SHA256,`<br>`class CryptoPP::`<br>`AlgorithmImpl<class`<br>`CryptoPP::`<br>`IteratedHash<`<br>`unsigned int, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`ByteOrder, 1>, 64,`<br>`class CryptoPP::`<br>`HashTransformation>`<br>`, class CryptoPP::`<br>`SHA256>>` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<class`<br>`CryptoPP::`<br>`IteratedHash<`<br>`unsigned int, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`ByteOrder, 1>, 64,`<br>`class CryptoPP::`<br>`HashTransformation>`<br>`, class CryptoPP::`<br>`SHA256>` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `CryptoPP::`<br>`IteratedHash<`<br>`unsigned int, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`ByteOrder, 1>, 64,`<br>`class CryptoPP::`<br>`HashTransformation>` | 0 | -1 | 0 | 4 | 64 | - |
| 5 | `CryptoPP::`<br>`IteratedHashBase<`<br>`unsigned int, class`<br>`CryptoPP::`<br>`HashTransformation>` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `CryptoPP::`<br>`HashTransformation` | 0 | -1 | 0 | 2 | 64 | - |
| 7 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 8 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124ff8` · subobject +0x0 · 24 slots

COL `0x1432d5c00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d460` | `FUN_14232d460` | - |
| 1 | `0x142334db0` | `FUN_142334db0` | - |
| 2 | `0x14232de60` | `FUN_14232de60` | - |
| 3 | `0x14230b300` | `IteratedHashBase::Update` | - |
| 4 | `0x142309ec0` | `IteratedHashBase::CreateUpdateSpace` | - |
| 5 | `0x140390650` | `CryptoPP::HashTransformation::Final` | - |
| 6 | `0x14230ab80` | `IteratedHashBase::Restart` | - |
| 7 | `0x142336330` | `FUN_142336330` | - |
| 8 | `0x1403901c0` | `IteratedHash::BlockSize` | - |
| 9 | `0x140390bf0` | `IteratedHashBase::OptimalBlockSize` | - |
| 10 | `0x140390c10` | `IteratedHashBase::OptimalDataAlignment` | - |
| 11 | `0x1403901d0` | `CryptoPP::HashTransformation::`<br>`CalculateDigest` | - |
| 12 | `0x140391000` | `CryptoPP::HashTransformation::Verify` | - |
| 13 | `0x140391050` | `CryptoPP::HashTransformation::`<br>`VerifyDigest` | - |
| 14 | `0x14230abf0` | `IteratedHashBase::TruncatedFinal` | - |
| 15 | `0x140390220` | `CryptoPP::HashTransformation::`<br>`CalculateTruncatedDigest` | - |
| 16 | `0x1423085e0` | `CryptoPP::HashTransformation::`<br>`TruncatedVerify` | - |
| 17 | `0x1403910a0` | `CryptoPP::HashTransformation::`<br>`VerifyTruncatedDigest` | - |
| 18 | `0x14233ea40` | `FUN_14233ea40` | - |
| 19 | `0x140390770` | `IteratedHash::GetByteOrder` | - |
| 20 | `0x14233e9b0` | `FUN_14233e9b0` | - |
| 21 | `0x14230be30` | `FUN_14230be30` | - |
| 22 | `0x140390590` | `IteratedHash::DataBuf` | - |
| 23 | `0x14234b6f0` | `FUN_14234b6f0` | - |

## CryptoPP::SignatureVerificationFilter

**class** · size 0x1 (scan) · bases `CryptoPP::FilterWithBufferedInput`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x14311e420` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SignatureVerificationFilter` · TD `0x143aa1458` · 2 RTTI vftables, 59 slots · flags: rtti-only, nested-class, sdk, size-scan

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

### Vftable `0x14311e420` · subobject +0x0 · 56 slots

COL `0x1432d3560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423118f0` | `FUN_1423118f0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142311b90` | `FUN_142311b90` | - |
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
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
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
| 47 | `0x142313080` | `FUN_142313080` | - |
| 48 | `0x140390820` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerived` | - |
| 49 | `0x142312780` | `FUN_142312780` | - |
| 50 | `0x140390ba0` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPutSingle` | - |
| 51 | `0x1423142e0` | `FUN_1423142e0` | - |
| 52 | `0x142314130` | `FUN_142314130` | - |
| 53 | `0x142313970` | `FUN_142313970` | - |
| 54 | `0x140390700` | `CryptoPP::FilterWithBufferedInput::`<br>`FlushDerived` | - |
| 55 | `0x140390b80` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPut` | - |

### Vftable `0x14311e5e8` · subobject +0x8 · 3 slots

COL `0x1432d3610` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423114d0` | `FUN_1423114d0` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::SignatureVerificationFilter::SignatureVerificationFailed

**class** · size 0x40 (scan) · bases `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::SignatureVerificationFilter` · vftable `0x14311e408` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SignatureVerificationFilter::SignatureVerificationFailed` · TD `0x143aa1120` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14311e408` · subobject +0x0 · 2 slots

COL `0x1432d3638` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423118b0` | `FUN_1423118b0` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::SimpleKeyAgreementDomain

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SimpleKeyAgreementDomain` · TD `0x143aa2948` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::SimpleKeyingInterface

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SimpleKeyingInterface` · TD `0x143a589c0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::HMAC_Base, class CryptoPP::HMAC<class CryptoPP::SHA1>>` · TD `0x143aa87c0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>, class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SimpleKeyingInterfaceImpl<class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>, class CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>>` · TD `0x143a58e10` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::SimpleProxyFilter

**class** · size 0x90 (scan) · bases `CryptoPP::ProxyFilter`, `CryptoPP::FilterWithBufferedInput`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x142d30918` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SimpleProxyFilter` · TD `0x143a58640` · 2 RTTI vftables, 59 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`ProxyFilter` | 0 | -1 | 0 | 7 | 64 | - |
| 2 | `CryptoPP::`<br>`FilterWithBufferedInput` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30918` · subobject +0x0 · 56 slots

COL `0x14322fd40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fd90` | `SimpleProxyFilter::CryptoPP::~CryptoPP` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x140390cf0` | `CryptoPP::FilterWithBufferedInput::Put2` | - |
| 6 | `0x140390de0` | `CryptoPP::FilterWithBufferedInput::`<br>`PutModifiable2` | - |
| 7 | `0x142313520` | `CryptoPP::FilterWithBufferedInput::`<br>`IsolatedInitialize` | - |
| 8 | `0x1423133e0` | `CryptoPP::ProxyFilter::IsolatedFlush` | - |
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
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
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
| 47 | `0x140390830` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerivedAndReturnNewSizes` | - |
| 48 | `0x140390820` | `CryptoPP::FilterWithBufferedInput::`<br>`InitializeDerived` | - |
| 49 | `0x1403906a0` | `CryptoPP::SimpleProxyFilter::FirstPut` | - |
| 50 | `0x140390ba0` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPutSingle` | - |
| 51 | `0x1423142b0` | `CryptoPP::ProxyFilter::NextPutMultiple` | - |
| 52 | `0x142314140` | `CryptoPP::ProxyFilter::NextPutModifiable` | - |
| 53 | `0x1403909a0` | `CryptoPP::SimpleProxyFilter::LastPut` | - |
| 54 | `0x140390700` | `CryptoPP::FilterWithBufferedInput::`<br>`FlushDerived` | - |
| 55 | `0x140390b80` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPut` | - |

### Vftable `0x142d30ae0` · subobject +0x8 · 3 slots

COL `0x14322ff08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038f984` | `SimpleProxyFilter::CryptoPP::~CryptoPP` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::Sink

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Sink` · TD `0x143a580c0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Source

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Source` · TD `0x143a58be8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::SourceTemplate<class CryptoPP::StringStore>

**class** · size 0x70 (scan) · bases `CryptoPP::Source`, `CryptoPP::InputRejecting<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x142d33078` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SourceTemplate<class CryptoPP::StringStore>` · TD `0x143a58c90` · 2 RTTI vftables, 54 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::Source` | 0 | -1 | 0 | 7 | 64 | - |
| 2 | `CryptoPP::`<br>`InputRejecting<`<br>`class CryptoPP::`<br>`Filter>` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 4 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d33078` · subobject +0x0 · 51 slots

COL `0x143230d68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8930` | `SourceTemplate::~SourceTemplate` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1403aa490` | `InputRejecting::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1403a99d0` | `SourceTemplate::IsolatedInitialize` | - |
| 8 | `0x1403a99b0` | `InputRejecting::IsolatedFlush` | - |
| 9 | `0x1403a9ab0` | `InputRejecting::IsolatedMessageSeriesEnd` | - |
| 10 | `0x142312cb0` | `CryptoPP::Filter::Initialize` | - |
| 11 | `0x1423128c0` | `CryptoPP::Filter::Flush` | - |
| 12 | `0x142313f60` | `CryptoPP::Filter::MessageSeriesEnd` | - |
| 13 | `0x1403ab0b0` | `SourceTemplate::SetAutoSignalPropagation` | - |
| 14 | `0x1403a9380` | `SourceTemplate::GetAutoSignalPropagation` | - |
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
| 34 | `0x1403a8ed0` | `InputRejecting::ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x1403a8e10` | `InputRejecting::ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390170` | `CryptoPP::Filter::Attachable` | - |
| 40 | `0x142311d50` | `CryptoPP::Filter::AttachedTransformation` | - |
| 41 | `0x142311d00` | `CryptoPP::Filter::AttachedTransformation` | - |
| 42 | `0x142312680` | `CryptoPP::Filter::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |
| 44 | `0x1423140f0` | `CryptoPP::Filter::NewDefaultAttachment` | - |
| 45 | `0x140390e50` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageEnd` | - |
| 46 | `0x140390e60` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageSeriesEnd` | - |
| 47 | `0x1403aa2e0` | `SourceTemplate::Pump2` | - |
| 48 | `0x1403aa3d0` | `SourceTemplate::PumpMessages2` | - |
| 49 | `0x1403aa350` | `SourceTemplate::PumpAll2` | - |
| 50 | `0x1403ab230` | `SourceTemplate::SourceExhausted` | - |

### Vftable `0x142d33218` · subobject +0x8 · 3 slots

COL `0x143230d90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a872c` | `SourceTemplate::~SourceTemplate` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::Store

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Store` · TD `0x143a58ac8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::StreamTransformation

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::StreamTransformation` · TD `0x143a58a30` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::StreamTransformationFilter

**class** · size 0xb8 (scan) · bases `CryptoPP::FilterWithBufferedInput`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable`, `CryptoPP::BlockPaddingSchemeDef`, `CryptoPP::FilterPutSpaceHelper` (RTTI) · namespace `CryptoPP` · vftable `0x14311da78` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::StreamTransformationFilter` · TD `0x143aa12c0` · 2 RTTI vftables, 59 slots · flags: rtti-only, nested-class, sdk, size-scan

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
| 9 | `CryptoPP::`<br>`FilterPutSpaceHelper` | 144 | -1 | 0 | 0 | 77 | - |

### Vftable `0x14311da78` · subobject +0x0 · 56 slots

COL `0x1432d2f38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423119a0` | `FUN_1423119a0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142311bc0` | `FUN_142311bc0` | - |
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
| 33 | `0x142305860` | `CryptoPP::BufferedTransformation::`<br>`ChannelCreatePutSpace` | - |
| 34 | `0x1423059f0` | `CryptoPP::BufferedTransformation::`<br>`ChannelPut2` | - |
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
| 53 | `0x142313ac0` | `FUN_142313ac0` | - |
| 54 | `0x140390700` | `CryptoPP::FilterWithBufferedInput::`<br>`FlushDerived` | - |
| 55 | `0x140390b80` | `CryptoPP::FilterWithBufferedInput::`<br>`NextPut` | - |

### Vftable `0x14311dc40` · subobject +0x8 · 3 slots

COL `0x1432d30f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423114dc` | `FUN_1423114dc` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::StringSinkTemplate<class std::basic_string<char, struct std::char_traits<char>, class std::allocator<char>>>

**class** · size 0x20 (scan) · bases `CryptoPP::Bufferless<class CryptoPP::Sink>`, `CryptoPP::Sink`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x142d30b00` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::StringSinkTemplate<class std::basic_string<char, struct std::char_traits<char>, class std::allocator<char>>>` · TD `0x143a586e0` · 2 RTTI vftables, 47 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::Sink>` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::Sink` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d30b00` · subobject +0x0 · 44 slots

COL `0x14322ff30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038fa50` | `StringSinkTemplate::~StringSinkTemplate` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x140390c30` | `StringSinkTemplate::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1403908e0` | `StringSinkTemplate::IsolatedInitialize` | - |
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

### Vftable `0x142d30c68` · subobject +0x8 · 3 slots

COL `0x14322ffd8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14038f954` | `StringSinkTemplate::~StringSinkTemplate` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::StringSource

**class** · size 0x70 (scan) · bases `CryptoPP::SourceTemplate<class CryptoPP::StringStore>`, `CryptoPP::Source`, `CryptoPP::InputRejecting<class CryptoPP::Filter>`, `CryptoPP::Filter`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x142d33238` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::StringSource` · TD `0x143a58c58` · 2 RTTI vftables, 54 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`SourceTemplate<`<br>`class CryptoPP::`<br>`StringStore>` | 0 | -1 | 0 | 8 | 64 | - |
| 2 | `CryptoPP::Source` | 0 | -1 | 0 | 7 | 64 | - |
| 3 | `CryptoPP::`<br>`InputRejecting<`<br>`class CryptoPP::`<br>`Filter>` | 0 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::Filter` | 0 | -1 | 0 | 5 | 64 | - |
| 5 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 6 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 7 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |
| 9 | `CryptoPP::`<br>`NotCopyable` | 24 | -1 | 0 | 0 | 64 | - |

### Vftable `0x142d33238` · subobject +0x0 · 51 slots

COL `0x143230bf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8bb0` | `StringSource::CryptoPP::~CryptoPP` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x140390570` | `CryptoPP::BufferedTransformation::`<br>`CreatePutSpace` | - |
| 4 | `0x140390280` | `CryptoPP::BufferedTransformation::`<br>`CanModifyInput` | - |
| 5 | `0x1403aa490` | `InputRejecting::Put2` | - |
| 6 | `0x140390d90` | `CryptoPP::BufferedTransformation::`<br>`PutModifiable2` | - |
| 7 | `0x1403a99d0` | `SourceTemplate::IsolatedInitialize` | - |
| 8 | `0x1403a99b0` | `InputRejecting::IsolatedFlush` | - |
| 9 | `0x1403a9ab0` | `InputRejecting::IsolatedMessageSeriesEnd` | - |
| 10 | `0x142312cb0` | `CryptoPP::Filter::Initialize` | - |
| 11 | `0x1423128c0` | `CryptoPP::Filter::Flush` | - |
| 12 | `0x142313f60` | `CryptoPP::Filter::MessageSeriesEnd` | - |
| 13 | `0x1403ab0b0` | `SourceTemplate::SetAutoSignalPropagation` | - |
| 14 | `0x1403a9380` | `SourceTemplate::GetAutoSignalPropagation` | - |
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
| 34 | `0x1403a8ed0` | `InputRejecting::ChannelPut2` | - |
| 35 | `0x142305a90` | `CryptoPP::BufferedTransformation::`<br>`ChannelPutModifiable2` | - |
| 36 | `0x1423058e0` | `CryptoPP::BufferedTransformation::`<br>`ChannelFlush` | - |
| 37 | `0x1403a8e10` | `InputRejecting::ChannelMessageSeriesEnd` | - |
| 38 | `0x1423076f0` | `CryptoPP::BufferedTransformation::`<br>`SetRetrievalChannel` | - |
| 39 | `0x140390170` | `CryptoPP::Filter::Attachable` | - |
| 40 | `0x142311d50` | `CryptoPP::Filter::AttachedTransformation` | - |
| 41 | `0x142311d00` | `CryptoPP::Filter::AttachedTransformation` | - |
| 42 | `0x142312680` | `CryptoPP::Filter::Detach` | - |
| 43 | `0x1423057e0` | `CryptoPP::BufferedTransformation::Attach` | - |
| 44 | `0x1423140f0` | `CryptoPP::Filter::NewDefaultAttachment` | - |
| 45 | `0x140390e50` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageEnd` | - |
| 46 | `0x140390e60` | `CryptoPP::Filter::`<br>`ShouldPropagateMessageSeriesEnd` | - |
| 47 | `0x1403aa2e0` | `SourceTemplate::Pump2` | - |
| 48 | `0x1403aa3d0` | `SourceTemplate::PumpMessages2` | - |
| 49 | `0x1403aa350` | `SourceTemplate::PumpAll2` | - |
| 50 | `0x1403ab230` | `SourceTemplate::SourceExhausted` | - |

### Vftable `0x142d333d8` · subobject +0x8 · 3 slots

COL `0x143230d40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8750` | `StringSource::CryptoPP::~CryptoPP` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::StringStore

**class** · size 0x40 (scan) · bases `CryptoPP::Store`, `CryptoPP::AutoSignaling<class CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>>`, `CryptoPP::InputRejecting<class CryptoPP::BufferedTransformation>`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x142d32ed8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::StringStore` · TD `0x143a58bb8` · 2 RTTI vftables, 48 slots · flags: rtti-only, nested-class, sdk, size-scan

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

### Vftable `0x142d32ed8` · subobject +0x0 · 45 slots

COL `0x143230980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a8bf0` | `StringStore::CryptoPP::~CryptoPP` | - |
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
| 31 | `0x142315b50` | `CryptoPP::StringStore::TransferTo2` | - |
| 32 | `0x142312590` | `CryptoPP::StringStore::CopyRangeTo2` | - |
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
| 44 | `0x142315890` | `CryptoPP::StringStore::StoreInitialize` | - |

### Vftable `0x142d33048` · subobject +0x8 · 3 slots

COL `0x143230a30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1403a875c` | `StringStore::CryptoPP::~CryptoPP` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::SymmetricCipher

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::SymmetricCipher` · TD `0x143a58a98` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Timer

**class** · size unknown · bases `CryptoPP::TimerBase` (RTTI) · namespace `CryptoPP` · vftable `0x143132138` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Timer` · TD `0x143aab300` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::TimerBase` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143132138` · subobject +0x0 · 2 slots

COL `0x1432df160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142391430` | `FUN_142391430` | - |
| 1 | `0x142391500` | `FUN_142391500` | - |

## CryptoPP::TimerBase

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::TimerBase` · TD `0x143aab2d0` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::TwoBases<class CryptoPP::BlockCipher, struct CryptoPP::Rijndael_Info>` · TD `0x143a58e90` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Unflushable<class CryptoPP::Filter>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Unflushable<class CryptoPP::Filter>` · TD `0x143a58600` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::UnknownOID

**class** · size 0x40 (scan) · bases `CryptoPP::BERDecodeErr`, `CryptoPP::InvalidArgument`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x143124908` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::UnknownOID` · TD `0x143aa1ab8` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`BERDecodeErr` | 0 | -1 | 0 | 3 | 64 | - |
| 2 | `CryptoPP::`<br>`InvalidArgument` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124908` · subobject +0x0 · 2 slots

COL `0x1432d4f50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d4d0` | `FUN_14232d4d0` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::VariableKeyLength<16, 0, 2147483647, 1, 4, 0>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::VariableKeyLength<16, 0, 2147483647, 1, 4, 0>` · TD `0x143aa8240` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::VariableKeyLength<16, 16, 32, 8, 4, 0>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::VariableKeyLength<16, 16, 32, 8, 4, 0>` · TD `0x143a58f50` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::Waitable

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::Waitable` · TD `0x143a58060` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::X509PublicKey

**class** · size unknown · bases `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143124c68` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::X509PublicKey` · TD `0x143aa3120` · 2 RTTI vftables, 20 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::PublicKey` | 8 | -1 | 0 | 2 | 64 | - |
| 4 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 5 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x143124c68` · subobject +0x0 · 9 slots

COL `0x1432d53a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d510` | `FUN_14232d510` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x1423322d0` | `FUN_1423322d0` | - |
| 6 | `0x142335e30` | `FUN_142335e30` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x143124cb8` · subobject +0x10 · 11 slots

COL `0x1432d54d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bba0` | `FUN_14232bba0` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346ab0` | `FUN_142346ab0` | - |
| 6 | `0x1423406a0` | `FUN_1423406a0` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::X917RNG

**class** · size 0x1 (scan) · bases `CryptoPP::RandomNumberGenerator`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::NotCopyable` (RTTI) · namespace `CryptoPP` · vftable `0x143131bd0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::X917RNG` · TD `0x143aab1e0` · 1 RTTI vftables, 11 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`RandomNumberGenerator` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`NotCopyable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143131bd0` · subobject +0x0 · 11 slots

COL `0x1432dedf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14238eb70` | `FUN_14238eb70` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14038fe50` | `CryptoPP::Algorithm::AlgorithmName` | - |
| 3 | `0x1403a96a0` | `CryptoPP::RandomNumberGenerator::`<br>`IncorporateEntropy` | - |
| 4 | `0x1403a8d90` | `CryptoPP::RandomNumberGenerator::`<br>`CanIncorporateEntropy` | - |
| 5 | `0x142306070` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateByte` | - |
| 6 | `0x142305f80` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateBit` | - |
| 7 | `0x142306380` | `CryptoPP::RandomNumberGenerator::`<br>`GenerateWord32` | - |
| 8 | `0x142306000` | `FUN_142306000` | - |
| 9 | `0x142305e70` | `CryptoPP::RandomNumberGenerator::`<br>`DiscardBytes` | - |
| 10 | `0x14238ecc0` | `FUN_14238ecc0` | - |

---
[Class Atlas](Class-Atlas) · [Class Atlas - sdk](Class-Atlas---sdk)

