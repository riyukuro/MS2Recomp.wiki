# SDK / third-party (RTTI only) (C - C)

[Class Atlas](Class-Atlas) · [Class Atlas - sdk](Class-Atlas---sdk) · 135 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## CryptoPP::CryptoMaterial::InvalidMaterial

**class** · size 0x40 (scan) · bases `CryptoPP::InvalidDataFormat`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP::CryptoMaterial` · vftable `0x143123cc8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CryptoMaterial::InvalidMaterial` · TD `0x143aa16c8` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InvalidDataFormat` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143123cc8` · subobject +0x0 · 2 slots

COL `0x1432d3b40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d280` | `FUN_14232d280` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::CryptoParameters

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CryptoParameters` · TD `0x143aa2768` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CTR_ModePolicy

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CTR_ModePolicy` · TD `0x143a591d8` · flags: rtti-only, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CustomFlushPropagation<class CryptoPP::Sink>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CustomFlushPropagation<class CryptoPP::Sink>` · TD `0x143aa14f0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::CustomSignalPropagation<class CryptoPP::Sink>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::CustomSignalPropagation<class CryptoPP::Sink>` · TD `0x143aa14a0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DERGeneralEncoder

**class** · size 0x60 (scan) · bases `CryptoPP::ByteQueue`, `CryptoPP::Bufferless<class CryptoPP::BufferedTransformation>`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x14312dfd8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DERGeneralEncoder` · TD `0x143aa3060` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::ByteQueue` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::`<br>`BufferedTransformation>` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312dfd8` · subobject +0x0 · 44 slots

COL `0x1432dbe80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14236d7a0` | `FUN_14236d7a0` | - |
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

### Vftable `0x14312e140` · subobject +0x8 · 3 slots

COL `0x1432dbea8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14236d748` | `FUN_14236d748` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::DERSequenceEncoder

**class** · size 0x60 (scan) · bases `CryptoPP::DERGeneralEncoder`, `CryptoPP::ByteQueue`, `CryptoPP::Bufferless<class CryptoPP::BufferedTransformation>`, `CryptoPP::BufferedTransformation`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::Waitable` (RTTI) · namespace `CryptoPP` · vftable `0x143124ae0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DERSequenceEncoder` · TD `0x143aa3028` · 2 RTTI vftables, 47 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DERGeneralEncoder` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::ByteQueue` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`Bufferless<class`<br>`CryptoPP::`<br>`BufferedTransformation>` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `CryptoPP::`<br>`BufferedTransformation` | 0 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::Waitable` | 8 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124ae0` · subobject +0x0 · 44 slots

COL `0x1432d5160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cf90` | `FUN_14232cf90` | - |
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

### Vftable `0x143124c48` · subobject +0x8 · 3 slots

COL `0x1432d5378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb40` | `FUN_14232bb40` | - |
| 1 | `0x142306770` | `CryptoPP::BufferedTransformation::`<br>`GetMaxWaitObjectCount` | - |
| 2 | `0x142306820` | `CryptoPP::BufferedTransformation::`<br>`GetWaitObjects` | - |

## CryptoPP::DH_Domain<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>

**class** · size 0xe8 (scan) · bases `CryptoPP::DL_SimpleKeyAgreementDomainBase<class CryptoPP::Integer>`, `CryptoPP::SimpleKeyAgreementDomain`, `CryptoPP::KeyAgreementAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable` (RTTI) · namespace `CryptoPP` · vftable `0x143125ce8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DH_Domain<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>` · TD `0x143aa3c00` · 1 RTTI vftables, 16 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_SimpleKeyAgreementDomainBase<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`SimpleKeyAgreementDomain` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`KeyAgreementAlgorithm` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CryptoPP::Algorithm` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `CryptoPP::Clonable` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143125ce8` · subobject +0x0 · 16 slots

COL `0x1432d70c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c0c0` | `FUN_14232c0c0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232f050` | `FUN_14232f050` | - |
| 3 | `0x14232d6b0` | `FUN_14232d6b0` | - |
| 4 | `0x14233a330` | `FUN_14233a330` | - |
| 5 | `0x14232d610` | `FUN_14232d610` | - |
| 6 | `0x142339d70` | `FUN_142339d70` | - |
| 7 | `0x14232dd80` | `FUN_14232dd80` | - |
| 8 | `0x142344200` | `FUN_142344200` | - |
| 9 | `0x142344f20` | `FUN_142344f20` | - |
| 10 | `0x142337ca0` | `FUN_142337ca0` | - |
| 11 | `0x142337da0` | `FUN_142337da0` | - |
| 12 | `0x1423061d0` | `FUN_1423061d0` | - |
| 13 | `0x14232d9a0` | `FUN_14232d9a0` | - |
| 14 | `0x14233a2c0` | `FUN_14233a2c0` | - |
| 15 | `0x14232d540` | `FUN_14232d540` | - |

## CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>

**class** · size unknown · bases `CryptoPP::DL_Algorithm_GDSA<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_ElgamalLikeSignatureAlgorithm<struct CryptoPP::EC2NPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b350` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>` · TD `0x143aa4c60` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ElgamalLikeSignatureAlgorithm<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b350` · subobject +0x0 · 5 slots

COL `0x1432d95b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142348260` | `FUN_142348260` | - |
| 1 | `0x14234e260` | `FUN_14234e260` | - |
| 2 | `0x142345ab0` | `FUN_142345ab0` | - |
| 3 | `0x142344f40` | `FUN_142344f40` | - |
| 4 | `0x1423469d0` | `FUN_1423469d0` | - |

## CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>

**class** · size unknown · bases `CryptoPP::DL_Algorithm_GDSA<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_ElgamalLikeSignatureAlgorithm<struct CryptoPP::ECPPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b580` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>` · TD `0x143aa5c10` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_Algorithm_GDSA<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ElgamalLikeSignatureAlgorithm<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b580` · subobject +0x0 · 5 slots

COL `0x1432d9fa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142348410` | `FUN_142348410` | - |
| 1 | `0x14234e530` | `FUN_14234e530` | - |
| 2 | `0x142345b10` | `FUN_142345b10` | - |
| 3 | `0x142344f60` | `FUN_142344f60` | - |
| 4 | `0x1423469f0` | `FUN_1423469f0` | - |

## CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>

**class** · size unknown · bases `CryptoPP::DL_ElgamalLikeSignatureAlgorithm<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x1431254e0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>` · TD `0x143aa38b0` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ElgamalLikeSignatureAlgorithm<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431254e0` · subobject +0x0 · 5 slots

COL `0x1432d6400` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423485c0` | `FUN_1423485c0` | - |
| 1 | `0x14234e800` | `FUN_14234e800` | - |
| 2 | `0x142345b70` | `FUN_142345b70` | - |
| 3 | `0x142344f80` | `FUN_142344f80` | - |
| 4 | `0x142346a10` | `FUN_142346a10` | - |

## CryptoPP::DL_Algorithm_GDSA<struct CryptoPP::EC2NPoint>

**class** · size unknown · bases `CryptoPP::DL_ElgamalLikeSignatureAlgorithm<struct CryptoPP::EC2NPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x14312aeb0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Algorithm_GDSA<struct CryptoPP::EC2NPoint>` · TD `0x143aa4a00` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ElgamalLikeSignatureAlgorithm<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312aeb0` · subobject +0x0 · 5 slots

COL `0x1432d9178` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142348260` | `FUN_142348260` | - |
| 1 | `0x14234e260` | `FUN_14234e260` | - |
| 2 | `0x142345ab0` | `FUN_142345ab0` | - |
| 3 | `0x142344f40` | `FUN_142344f40` | - |
| 4 | `0x1423469d0` | `FUN_1423469d0` | - |

## CryptoPP::DL_Algorithm_GDSA<struct CryptoPP::ECPPoint>

**class** · size unknown · bases `CryptoPP::DL_ElgamalLikeSignatureAlgorithm<struct CryptoPP::ECPPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x14312ae80` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Algorithm_GDSA<struct CryptoPP::ECPPoint>` · TD `0x143aa4950` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ElgamalLikeSignatureAlgorithm<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312ae80` · subobject +0x0 · 5 slots

COL `0x1432d90a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142348410` | `FUN_142348410` | - |
| 1 | `0x14234e530` | `FUN_14234e530` | - |
| 2 | `0x142345b10` | `FUN_142345b10` | - |
| 3 | `0x142344f60` | `FUN_142344f60` | - |
| 4 | `0x1423469f0` | `FUN_1423469f0` | - |

## CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>

**class** · size unknown · bases `CryptoPP::DL_ElgamalLikeSignatureAlgorithm<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x1431302d8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>` · TD `0x143aa8620` · 1 RTTI vftables, 5 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ElgamalLikeSignatureAlgorithm<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431302d8` · subobject +0x0 · 5 slots

COL `0x1432dce68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423790e0` | `FUN_1423790e0` | - |
| 1 | `0x14237b090` | `FUN_14237b090` | - |
| 2 | `0x142345b70` | `FUN_142345b70` | - |
| 3 | `0x142344f80` | `FUN_142344f80` | - |
| 4 | `0x142346a10` | `FUN_142346a10` | - |

## CryptoPP::DL_BadElement

**class** · size 0x40 (scan) · bases `CryptoPP::InvalidDataFormat`, `CryptoPP::Exception`, `std::exception` (RTTI) · namespace `CryptoPP` · vftable `0x143124eb8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_BadElement` · TD `0x143aa1738` · 1 RTTI vftables, 2 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`InvalidDataFormat` | 0 | -1 | 0 | 2 | 64 | - |
| 2 | `CryptoPP::Exception` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `std::exception` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124eb8` · subobject +0x0 · 2 slots

COL `0x1432d5980` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cfd0` | `FUN_14232cfd0` | - |
| 1 | `0x140392020` | `CryptoPP::Exception::what` | - |

## CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>` · TD `0x143aa7150` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>>` · TD `0x143aa5460` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>>` · TD `0x143aa6410` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>` · TD `0x143aa7690` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>>` · TD `0x143aa5bb0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>>` · TD `0x143aa6b50` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_CryptoSystemBase<class CryptoPP::PK_Decryptor, class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_CryptoSystemBase<class CryptoPP::PK_Decryptor, class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>` · TD `0x143aaa890` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_CryptoSystemBase<class CryptoPP::PK_Encryptor, class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_CryptoSystemBase<class CryptoPP::PK_Encryptor, class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>` · TD `0x143aab0d0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>` · TD `0x143aaa840` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_DecryptorImpl<struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>>

**class** · size 0x198 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>, struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>>`, `CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>`, `CryptoPP::DL_CryptoSystemBase<class CryptoPP::PK_Decryptor, class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>`, `CryptoPP::PK_Decryptor`, `CryptoPP::PK_CryptoSystem`, `CryptoPP::PrivateKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>` (RTTI) · namespace `CryptoPP` · vftable `0x1431301b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_DecryptorImpl<struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>>` · TD `0x143aaa0d0` · 3 RTTI vftables, 20 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_DecryptorBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_CryptoSchemeOptions<`<br>`struct CryptoPP::`<br>`DLIES<struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>, 1>, struct`<br>`CryptoPP::`<br>`DL_CryptoKeys_GFP,`<br>`class CryptoPP::`<br>`DL_KeyAgreementAlgorithm_DH<`<br>`class CryptoPP::`<br>`Integer, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>>, class`<br>`CryptoPP::`<br>`DL_KeyDerivationAlgorithm_P1363<`<br>`class CryptoPP::`<br>`Integer, 1, class`<br>`CryptoPP::`<br>`P1363_KDF2<class`<br>`CryptoPP::SHA1>>`<br>`, class CryptoPP::`<br>`DL_EncryptionAlgorithm_Xor<`<br>`class CryptoPP::`<br>`HMAC<class CryptoPP:`<br>`:SHA1>, 1>>,`<br>`class CryptoPP::`<br>`DL_PrivateKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GF`<br>`P_DefaultSafePrime>>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_DecryptorBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_CryptoSchemeOptions<`<br>`struct CryptoPP::`<br>`DLIES<struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>, 1>, struct`<br>`CryptoPP::`<br>`DL_CryptoKeys_GFP,`<br>`class CryptoPP::`<br>`DL_KeyAgreementAlgorithm_DH<`<br>`class CryptoPP::`<br>`Integer, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>>, class`<br>`CryptoPP::`<br>`DL_KeyDerivationAlgorithm_P1363<`<br>`class CryptoPP::`<br>`Integer, 1, class`<br>`CryptoPP::`<br>`P1363_KDF2<class`<br>`CryptoPP::SHA1>>`<br>`, class CryptoPP::`<br>`DL_EncryptionAlgorithm_Xor<`<br>`class CryptoPP::`<br>`HMAC<class CryptoPP:`<br>`:SHA1>, 1>>,`<br>`class CryptoPP::`<br>`DL_PrivateKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GF`<br>`P_DefaultSafePrime>>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_DecryptorBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::DLIES<`<br>`struct CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>, 1>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_DecryptorBase<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_CryptoSystemBase<`<br>`class CryptoPP::`<br>`PK_Decryptor, class`<br>`CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Decryptor` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_CryptoSystem` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431301b0` · subobject +0x0 · 11 slots

COL `0x1432de148` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374a10` | `FUN_142374a10` | - |
| 1 | `0x142378640` | `FUN_142378640` | - |
| 2 | `0x142376410` | `FUN_142376410` | - |
| 3 | `0x1423788c0` | `FUN_1423788c0` | - |
| 4 | `0x142377080` | `FUN_142377080` | - |
| 5 | `0x142377090` | `FUN_142377090` | - |
| 6 | `0x142376980` | `FUN_142376980` | - |
| 7 | `0x142305c40` | `FUN_142305c40` | - |
| 8 | `0x142377e80` | `FUN_142377e80` | - |
| 9 | `0x142377ea0` | `FUN_142377ea0` | - |
| 10 | `0x142378140` | `FUN_142378140` | - |

### Vftable `0x143130210` · subobject +0x8 · 7 slots

COL `0x1432de538` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423748b4` | `FUN_1423748b4` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x142375270` | `FUN_142375270` | - |
| 3 | `0x14232d6d0` | `FUN_14232d6d0` | - |
| 4 | `0x14233a350` | `FUN_14233a350` | - |
| 5 | `0x1423751f0` | `FUN_1423751f0` | - |
| 6 | `0x14233a990` | `FUN_14233a990` | - |

### Vftable `0x143130250` · subobject +0x10 · 2 slots

COL `0x1432de560` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142375190` | `FUN_142375190` | - |
| 1 | `0x142377ec0` | `FUN_142377ec0` | - |

## CryptoPP::DL_ElgamalLikeSignatureAlgorithm<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ElgamalLikeSignatureAlgorithm<class CryptoPP::Integer>` · TD `0x143aa3900` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ElgamalLikeSignatureAlgorithm<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ElgamalLikeSignatureAlgorithm<struct CryptoPP::EC2NPoint>` · TD `0x143aa4a50` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ElgamalLikeSignatureAlgorithm<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ElgamalLikeSignatureAlgorithm<struct CryptoPP::ECPPoint>` · TD `0x143aa49a0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>

**class** · size unknown · bases `CryptoPP::DL_SymmetricEncryptionAlgorithm` (RTTI) · namespace `CryptoPP` · vftable `0x143130288` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>` · TD `0x143aaa060` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_SymmetricEncryptionAlgorithm` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143130288` · subobject +0x0 · 6 slots

COL `0x1432de0c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142378980` | `FUN_142378980` | - |
| 1 | `0x142378160` | `FUN_142378160` | - |
| 2 | `0x142378130` | `FUN_142378130` | - |
| 3 | `0x142378060` | `FUN_142378060` | - |
| 4 | `0x142379dd0` | `FUN_142379dd0` | - |
| 5 | `0x142379b40` | `FUN_142379b40` | - |

## CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>` · TD `0x143aab080` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_EncryptorImpl<struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>>

**class** · size 0x190 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>, struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>>`, `CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>`, `CryptoPP::DL_CryptoSystemBase<class CryptoPP::PK_Encryptor, class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>`, `CryptoPP::PK_Encryptor`, `CryptoPP::PK_CryptoSystem`, `CryptoPP::PublicKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312fe28` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_EncryptorImpl<struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>>` · TD `0x143aaa910` · 3 RTTI vftables, 20 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_EncryptorBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_CryptoSchemeOptions<`<br>`struct CryptoPP::`<br>`DLIES<struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>, 1>, struct`<br>`CryptoPP::`<br>`DL_CryptoKeys_GFP,`<br>`class CryptoPP::`<br>`DL_KeyAgreementAlgorithm_DH<`<br>`class CryptoPP::`<br>`Integer, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>>, class`<br>`CryptoPP::`<br>`DL_KeyDerivationAlgorithm_P1363<`<br>`class CryptoPP::`<br>`Integer, 1, class`<br>`CryptoPP::`<br>`P1363_KDF2<class`<br>`CryptoPP::SHA1>>`<br>`, class CryptoPP::`<br>`DL_EncryptionAlgorithm_Xor<`<br>`class CryptoPP::`<br>`HMAC<class CryptoPP:`<br>`:SHA1>, 1>>,`<br>`class CryptoPP::`<br>`DL_PublicKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GF`<br>`P_DefaultSafePrime>>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_EncryptorBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::`<br>`DL_CryptoSchemeOptions<`<br>`struct CryptoPP::`<br>`DLIES<struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>, 1>, struct`<br>`CryptoPP::`<br>`DL_CryptoKeys_GFP,`<br>`class CryptoPP::`<br>`DL_KeyAgreementAlgorithm_DH<`<br>`class CryptoPP::`<br>`Integer, struct`<br>`CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>>, class`<br>`CryptoPP::`<br>`DL_KeyDerivationAlgorithm_P1363<`<br>`class CryptoPP::`<br>`Integer, 1, class`<br>`CryptoPP::`<br>`P1363_KDF2<class`<br>`CryptoPP::SHA1>>`<br>`, class CryptoPP::`<br>`DL_EncryptionAlgorithm_Xor<`<br>`class CryptoPP::`<br>`HMAC<class CryptoPP:`<br>`:SHA1>, 1>>,`<br>`class CryptoPP::`<br>`DL_PublicKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GF`<br>`P_DefaultSafePrime>>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_EncryptorBase<`<br>`class CryptoPP::`<br>`Integer>, struct`<br>`CryptoPP::DLIES<`<br>`struct CryptoPP::`<br>`EnumToType<enum`<br>`CryptoPP::`<br>`CofactorMultiplicationOption,`<br>`0>, 1>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_EncryptorBase<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_CryptoSystemBase<`<br>`class CryptoPP::`<br>`PK_Encryptor, class`<br>`CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>`<br>`>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Encryptor` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_CryptoSystem` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>`<br>`>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312fe28` · subobject +0x0 · 11 slots

COL `0x1432de588` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374a90` | `FUN_142374a90` | - |
| 1 | `0x1423786c0` | `FUN_1423786c0` | - |
| 2 | `0x142376480` | `FUN_142376480` | - |
| 3 | `0x142378920` | `FUN_142378920` | - |
| 4 | `0x142377080` | `FUN_142377080` | - |
| 5 | `0x142377090` | `FUN_142377090` | - |
| 6 | `0x142376de0` | `FUN_142376de0` | - |
| 7 | `0x142305d00` | `FUN_142305d00` | - |
| 8 | `0x142377e90` | `FUN_142377e90` | - |
| 9 | `0x142377eb0` | `FUN_142377eb0` | - |
| 10 | `0x142378150` | `FUN_142378150` | - |

### Vftable `0x14312fe88` · subobject +0x8 · 7 slots

COL `0x1432de978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423748c0` | `FUN_1423748c0` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x1423752a0` | `FUN_1423752a0` | - |
| 3 | `0x14232d6f0` | `FUN_14232d6f0` | - |
| 4 | `0x14233a370` | `FUN_14233a370` | - |
| 5 | `0x142375220` | `FUN_142375220` | - |
| 6 | `0x14233aa90` | `FUN_14233aa90` | - |

### Vftable `0x14312fec8` · subobject +0x10 · 2 slots

COL `0x1432de9a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423751a0` | `FUN_1423751a0` | - |
| 1 | `0x142377ed0` | `FUN_142377ed0` | - |

## CryptoPP::DL_FixedBasePrecomputation<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable `0x143124ef0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_FixedBasePrecomputation<class CryptoPP::Integer>` · TD `0x143aa3410` · 1 RTTI vftables, 8 slots · flags: rtti-only, template-instantiation, nested-class, sdk

### Vftable `0x143124ef0` · subobject +0x0 · 8 slots

COL `0x1432d5ae0` · cdOffset 0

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

## CryptoPP::DL_FixedBasePrecomputation<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable `0x143126188` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_FixedBasePrecomputation<struct CryptoPP::EC2NPoint>` · TD `0x143aa4110` · 1 RTTI vftables, 8 slots · flags: rtti-only, template-instantiation, nested-class, sdk

### Vftable `0x143126188` · subobject +0x0 · 8 slots

COL `0x1432d7818` · cdOffset 0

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

## CryptoPP::DL_FixedBasePrecomputation<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable `0x1431262f8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_FixedBasePrecomputation<struct CryptoPP::ECPPoint>` · TD `0x143aa42c0` · 1 RTTI vftables, 8 slots · flags: rtti-only, template-instantiation, nested-class, sdk

### Vftable `0x1431262f8` · subobject +0x0 · 8 slots

COL `0x1432d7ad8` · cdOffset 0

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

## CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>

**class** · size unknown · bases `CryptoPP::DL_FixedBasePrecomputation<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x143124f38` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>` · TD `0x143aa33b0` · 1 RTTI vftables, 8 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_FixedBasePrecomputation<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124f38` · subobject +0x0 · 8 slots

COL `0x1432d5a10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142340380` | `FUN_142340380` | - |
| 1 | `0x142347c10` | `FUN_142347c10` | - |
| 2 | `0x1423396f0` | `FUN_1423396f0` | - |
| 3 | `0x142342e40` | `FUN_142342e40` | - |
| 4 | `0x142340b90` | `FUN_142340b90` | - |
| 5 | `0x142346d60` | `FUN_142346d60` | - |
| 6 | `0x142336cf0` | `FUN_142336cf0` | - |
| 7 | `0x142332f80` | `FUN_142332f80` | - |

## CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::EC2NPoint>

**class** · size unknown · bases `CryptoPP::DL_FixedBasePrecomputation<struct CryptoPP::EC2NPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x1431261d0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::EC2NPoint>` · TD `0x143aa40b0` · 1 RTTI vftables, 8 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_FixedBasePrecomputation<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431261d0` · subobject +0x0 · 8 slots

COL `0x1432d7748` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142340350` | `FUN_142340350` | - |
| 1 | `0x142347810` | `FUN_142347810` | - |
| 2 | `0x142339690` | `FUN_142339690` | - |
| 3 | `0x142342b70` | `FUN_142342b70` | - |
| 4 | `0x1423406f0` | `FUN_1423406f0` | - |
| 5 | `0x142346b00` | `FUN_142346b00` | - |
| 6 | `0x142336980` | `FUN_142336980` | - |
| 7 | `0x142332b80` | `FUN_142332b80` | - |

## CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::ECPPoint>

**class** · size unknown · bases `CryptoPP::DL_FixedBasePrecomputation<struct CryptoPP::ECPPoint>` (RTTI) · namespace `CryptoPP` · vftable `0x143126340` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::ECPPoint>` · TD `0x143aa4260` · 1 RTTI vftables, 8 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_FixedBasePrecomputation<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143126340` · subobject +0x0 · 8 slots

COL `0x1432d7a08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142340360` | `FUN_142340360` | - |
| 1 | `0x142347a00` | `FUN_142347a00` | - |
| 2 | `0x1423396c0` | `FUN_1423396c0` | - |
| 3 | `0x142342cd0` | `FUN_142342cd0` | - |
| 4 | `0x142340940` | `FUN_142340940` | - |
| 5 | `0x142346c30` | `FUN_142346c30` | - |
| 6 | `0x142336b40` | `FUN_142336b40` | - |
| 7 | `0x142332d80` | `FUN_142332d80` | - |

## CryptoPP::DL_GroupParameters<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParameters<class CryptoPP::Integer>` · TD `0x143aa1c60` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_GroupParameters<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParameters<struct CryptoPP::EC2NPoint>` · TD `0x143aa1fe0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_GroupParameters<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParameters<struct CryptoPP::ECPPoint>` · TD `0x143aa1f40` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_GroupParameters_DSA

**class** · size 0xe0 (scan) · bases `CryptoPP::DL_GroupParameters_GFP`, `CryptoPP::DL_GroupParameters_IntegerBasedImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>>`, `CryptoPP::DL_GroupParametersImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>, class CryptoPP::DL_GroupParameters_IntegerBased>`, `CryptoPP::DL_GroupParameters_IntegerBased`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::DL_GroupParameters<class CryptoPP::Integer>>`, `CryptoPP::ASN1Object`, `CryptoPP::DL_GroupParameters<class CryptoPP::Integer>`, `CryptoPP::CryptoParameters`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143125510` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParameters_DSA` · TD `0x143aa1c28` · 3 RTTI vftables, 40 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupParameters_GFP` | 0 | -1 | 0 | 10 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_GroupParameters_In`<br>`tegerBasedImpl<class`<br>`CryptoPP::`<br>`ModExpPrecomputation,`<br>`class CryptoPP::`<br>`DL_FixedBasePrecomputationImpl<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 9 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_GroupParametersImpl<`<br>`class CryptoPP::`<br>`ModExpPrecomputation,`<br>`class CryptoPP::`<br>`DL_FixedBasePrecomputationImpl<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_GroupParameters_IntegerBased>` | 0 | -1 | 0 | 8 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_GroupParameters_IntegerBased` | 0 | -1 | 0 | 7 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`DL_GroupParameters<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 6 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`DL_GroupParameters<`<br>`class CryptoPP::`<br>`Integer>` | 8 | -1 | 0 | 4 | 64 | - |
| 8 | `CryptoPP::`<br>`CryptoParameters` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 11 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x143125510` · subobject +0x0 · 8 slots

COL `0x1432d6578` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d010` | `FUN_14232d010` | - |
| 1 | `0x142375f80` | `FUN_142375f80` | - |
| 2 | `0x142376700` | `FUN_142376700` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x14233a510` | `FUN_14233a510` | - |
| 5 | `0x142347f30` | `FUN_142347f30` | - |
| 6 | `0x142339ee0` | `FUN_142339ee0` | - |
| 7 | `0x142377de0` | `FUN_142377de0` | - |

### Vftable `0x143125558` · subobject +0x8 · 21 slots

COL `0x1432d6650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377540` | `FUN_142377540` | - |
| 1 | `0x14233cce0` | `FUN_14233cce0` | - |
| 2 | `0x142348200` | `FUN_142348200` | - |
| 3 | `0x142336fa0` | `FUN_142336fa0` | - |
| 4 | `0x142337130` | `FUN_142337130` | - |
| 5 | `0x14233a250` | `FUN_14233a250` | - |
| 6 | `0x142339770` | `FUN_142339770` | - |
| 7 | `0x14232d600` | `FUN_14232d600` | - |
| 8 | `0x14233cd50` | `FUN_14233cd50` | - |
| 9 | `0x142377f20` | `FUN_142377f20` | - |
| 10 | `0x14233a110` | `FUN_14233a110` | - |
| 11 | `0x142339930` | `FUN_142339930` | - |
| 12 | `0x142339ec0` | `FUN_142339ec0` | - |
| 13 | `0x142336730` | `FUN_142336730` | - |
| 14 | `0x1423768c0` | `FUN_1423768c0` | - |
| 15 | `0x1423353e0` | `FUN_1423353e0` | - |
| 16 | `0x14237ade0` | `FUN_14237ade0` | - |
| 17 | `0x14237aa70` | `FUN_14237aa70` | - |
| 18 | `0x142337350` | `FUN_142337350` | - |
| 19 | `0x142340320` | `FUN_142340320` | - |
| 20 | `0x142379250` | `FUN_142379250` | - |

### Vftable `0x143125608` · subobject +0xd8 · 11 slots

COL `0x1432d6678` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb4c` | `FUN_14232bb4c` | - |
| 1 | `0x14233e940` | `FUN_14233e940` | - |
| 2 | `0x14232faf8` | `FUN_14232faf8` | - |
| 3 | `0x14234cf9c` | `FUN_14234cf9c` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a2c` | `FUN_142346a2c` | - |
| 6 | `0x14234061c` | `FUN_14234061c` | - |
| 7 | `0x14234c674` | `FUN_14234c674` | - |
| 8 | `0x1423430ac` | `FUN_1423430ac` | - |
| 9 | `0x142340edc` | `FUN_142340edc` | - |
| 10 | `0x142346ffc` | `FUN_142346ffc` | - |

## CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>

**class** · size unknown · bases `CryptoPP::DL_GroupParametersImpl<class CryptoPP::EcPrecomputation<class CryptoPP::EC2N>, class CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::EC2NPoint>, class CryptoPP::DL_GroupParameters<struct CryptoPP::EC2NPoint>>`, `CryptoPP::DL_GroupParameters<struct CryptoPP::EC2NPoint>`, `CryptoPP::CryptoParameters`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a278` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>` · TD `0x143aa1b10` · 2 RTTI vftables, 32 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupParametersImpl<`<br>`class CryptoPP::`<br>`EcPrecomputation<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_FixedBasePrecomputationImpl<`<br>`struct CryptoPP::`<br>`EC2NPoint>, class`<br>`CryptoPP::`<br>`DL_GroupParameters<`<br>`struct CryptoPP::`<br>`EC2NPoint>>` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_GroupParameters<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`CryptoParameters` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 6 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x14312a278` · subobject +0x0 · 21 slots

COL `0x1432d7ee8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423380c0` | `FUN_1423380c0` | - |
| 1 | `0x14233cc40` | `FUN_14233cc40` | - |
| 2 | `0x142348140` | `FUN_142348140` | - |
| 3 | `0x142336ec0` | `FUN_142336ec0` | - |
| 4 | `0x142337010` | `FUN_142337010` | - |
| 5 | `0x14233a230` | `FUN_14233a230` | - |
| 6 | `0x142339750` | `FUN_142339750` | - |
| 7 | `0x14232d5e0` | `FUN_14232d5e0` | - |
| 8 | `0x14233cd30` | `FUN_14233cd30` | - |
| 9 | `0x14233a390` | `FUN_14233a390` | - |
| 10 | `0x142339f60` | `FUN_142339f60` | - |
| 11 | `0x1423399c0` | `FUN_1423399c0` | - |
| 12 | `0x142339e40` | `FUN_142339e40` | - |
| 13 | `0x142336670` | `FUN_142336670` | - |
| 14 | `0x142336120` | `FUN_142336120` | - |
| 15 | `0x142335320` | `FUN_142335320` | - |
| 16 | `0x14234db00` | `FUN_14234db00` | - |
| 17 | `0x14234d610` | `FUN_14234d610` | - |
| 18 | `0x142337330` | `FUN_142337330` | - |
| 19 | `0x142340300` | `FUN_142340300` | - |
| 20 | `0x142349880` | `FUN_142349880` | - |

### Vftable `0x14312a328` · subobject +0x198 · 11 slots

COL `0x1432d8078` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b924` | `FUN_14232b924` | - |
| 1 | `0x14233d7f8` | `FUN_14233d7f8` | - |
| 2 | `0x14232f264` | `FUN_14232f264` | - |
| 3 | `0x14234cdd4` | `FUN_14234cdd4` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346e90` | `FUN_142346e90` | - |
| 6 | `0x142340d50` | `FUN_142340d50` | - |
| 7 | `0x14234c624` | `FUN_14234c624` | - |
| 8 | `0x142342f60` | `FUN_142342f60` | - |
| 9 | `0x142340dbc` | `FUN_142340dbc` | - |
| 10 | `0x142346efc` | `FUN_142346efc` | - |

## CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>

**class** · size unknown · bases `CryptoPP::DL_GroupParametersImpl<class CryptoPP::EcPrecomputation<class CryptoPP::ECP>, class CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::ECPPoint>, class CryptoPP::DL_GroupParameters<struct CryptoPP::ECPPoint>>`, `CryptoPP::DL_GroupParameters<struct CryptoPP::ECPPoint>`, `CryptoPP::CryptoParameters`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a050` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>` · TD `0x143aa1b60` · 2 RTTI vftables, 32 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupParametersImpl<`<br>`class CryptoPP::`<br>`EcPrecomputation<`<br>`class CryptoPP::`<br>`ECP>, class CryptoPP:`<br>`:`<br>`DL_FixedBasePrecomputationImpl<`<br>`struct CryptoPP::`<br>`ECPPoint>, class`<br>`CryptoPP::`<br>`DL_GroupParameters<`<br>`struct CryptoPP::`<br>`ECPPoint>>` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_GroupParameters<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`CryptoParameters` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 6 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x14312a050` · subobject +0x0 · 21 slots

COL `0x1432d7ce0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142338120` | `FUN_142338120` | - |
| 1 | `0x14233cc90` | `FUN_14233cc90` | - |
| 2 | `0x1423481a0` | `FUN_1423481a0` | - |
| 3 | `0x142336f30` | `FUN_142336f30` | - |
| 4 | `0x1423370a0` | `FUN_1423370a0` | - |
| 5 | `0x14233a240` | `FUN_14233a240` | - |
| 6 | `0x142339760` | `FUN_142339760` | - |
| 7 | `0x14232d5f0` | `FUN_14232d5f0` | - |
| 8 | `0x14233cd40` | `FUN_14233cd40` | - |
| 9 | `0x14233a420` | `FUN_14233a420` | - |
| 10 | `0x142339ff0` | `FUN_142339ff0` | - |
| 11 | `0x142339b90` | `FUN_142339b90` | - |
| 12 | `0x142339e70` | `FUN_142339e70` | - |
| 13 | `0x1423366d0` | `FUN_1423366d0` | - |
| 14 | `0x142336230` | `FUN_142336230` | - |
| 15 | `0x1423353c0` | `FUN_1423353c0` | - |
| 16 | `0x14234deb0` | `FUN_14234deb0` | - |
| 17 | `0x14234d880` | `FUN_14234d880` | - |
| 18 | `0x142337340` | `FUN_142337340` | - |
| 19 | `0x142340310` | `FUN_142340310` | - |
| 20 | `0x142349890` | `FUN_142349890` | - |

### Vftable `0x14312a100` · subobject +0x150 · 11 slots

COL `0x1432d7e70` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b930` | `FUN_14232b930` | - |
| 1 | `0x14233da68` | `FUN_14233da68` | - |
| 2 | `0x14232f6d0` | `FUN_14232f6d0` | - |
| 3 | `0x14234ceac` | `FUN_14234ceac` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346e90` | `FUN_142346e90` | - |
| 6 | `0x142340d50` | `FUN_142340d50` | - |
| 7 | `0x14234c644` | `FUN_14234c644` | - |
| 8 | `0x142342ffc` | `FUN_142342ffc` | - |
| 9 | `0x142340e3c` | `FUN_142340e3c` | - |
| 10 | `0x142346f6c` | `FUN_142346f6c` | - |

## CryptoPP::DL_GroupParameters_GFP

**class** · size 0xe0 (scan) · bases `CryptoPP::DL_GroupParameters_IntegerBasedImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>>`, `CryptoPP::DL_GroupParametersImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>, class CryptoPP::DL_GroupParameters_IntegerBased>`, `CryptoPP::DL_GroupParameters_IntegerBased`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::DL_GroupParameters<class CryptoPP::Integer>>`, `CryptoPP::ASN1Object`, `CryptoPP::DL_GroupParameters<class CryptoPP::Integer>`, `CryptoPP::CryptoParameters`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143125220` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParameters_GFP` · TD `0x143aa1768` · 3 RTTI vftables, 40 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupParameters_In`<br>`tegerBasedImpl<class`<br>`CryptoPP::`<br>`ModExpPrecomputation,`<br>`class CryptoPP::`<br>`DL_FixedBasePrecomputationImpl<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_GroupParametersImpl<`<br>`class CryptoPP::`<br>`ModExpPrecomputation,`<br>`class CryptoPP::`<br>`DL_FixedBasePrecomputationImpl<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_GroupParameters_IntegerBased>` | 0 | -1 | 0 | 8 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_GroupParameters_IntegerBased` | 0 | -1 | 0 | 7 | 64 | - |
| 4 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`DL_GroupParameters<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 6 | `CryptoPP::`<br>`DL_GroupParameters<`<br>`class CryptoPP::`<br>`Integer>` | 8 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`CryptoParameters` | 8 | -1 | 0 | 3 | 64 | - |
| 8 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x143125220` · subobject +0x0 · 8 slots

COL `0x1432d61b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d050` | `FUN_14232d050` | - |
| 1 | `0x142375f80` | `FUN_142375f80` | - |
| 2 | `0x142376700` | `FUN_142376700` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x14233a510` | `FUN_14233a510` | - |
| 5 | `0x142347f30` | `FUN_142347f30` | - |
| 6 | `0x142339ee0` | `FUN_142339ee0` | - |
| 7 | `0x142377de0` | `FUN_142377de0` | - |

### Vftable `0x143125268` · subobject +0x8 · 21 slots

COL `0x1432d6288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377930` | `FUN_142377930` | - |
| 1 | `0x14233cce0` | `FUN_14233cce0` | - |
| 2 | `0x142348200` | `FUN_142348200` | - |
| 3 | `0x142336fa0` | `FUN_142336fa0` | - |
| 4 | `0x142337130` | `FUN_142337130` | - |
| 5 | `0x14233a250` | `FUN_14233a250` | - |
| 6 | `0x142339770` | `FUN_142339770` | - |
| 7 | `0x14232d600` | `FUN_14232d600` | - |
| 8 | `0x14233cd50` | `FUN_14233cd50` | - |
| 9 | `0x142377f20` | `FUN_142377f20` | - |
| 10 | `0x14233a110` | `FUN_14233a110` | - |
| 11 | `0x142339930` | `FUN_142339930` | - |
| 12 | `0x142339ec0` | `FUN_142339ec0` | - |
| 13 | `0x142336730` | `FUN_142336730` | - |
| 14 | `0x1423768c0` | `FUN_1423768c0` | - |
| 15 | `0x1423353e0` | `FUN_1423353e0` | - |
| 16 | `0x14237ae80` | `FUN_14237ae80` | - |
| 17 | `0x14237aa70` | `FUN_14237aa70` | - |
| 18 | `0x142337350` | `FUN_142337350` | - |
| 19 | `0x142340320` | `FUN_142340320` | - |
| 20 | `0x142379250` | `FUN_142379250` | - |

### Vftable `0x143125318` · subobject +0xd8 · 11 slots

COL `0x1432d62b0` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb60` | `FUN_14232bb60` | - |
| 1 | `0x14233e940` | `FUN_14233e940` | - |
| 2 | `0x14232faf8` | `FUN_14232faf8` | - |
| 3 | `0x14234cf9c` | `FUN_14234cf9c` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a2c` | `FUN_142346a2c` | - |
| 6 | `0x14234061c` | `FUN_14234061c` | - |
| 7 | `0x14234c674` | `FUN_14234c674` | - |
| 8 | `0x1423430ac` | `FUN_1423430ac` | - |
| 9 | `0x142340edc` | `FUN_142340edc` | - |
| 10 | `0x142346ffc` | `FUN_142346ffc` | - |

## CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime

**class** · size 0xe0 (scan) · bases `CryptoPP::DL_GroupParameters_GFP`, `CryptoPP::DL_GroupParameters_IntegerBasedImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>>`, `CryptoPP::DL_GroupParametersImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>, class CryptoPP::DL_GroupParameters_IntegerBased>`, `CryptoPP::DL_GroupParameters_IntegerBased`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::DL_GroupParameters<class CryptoPP::Integer>>`, `CryptoPP::ASN1Object`, `CryptoPP::DL_GroupParameters<class CryptoPP::Integer>`, `CryptoPP::CryptoParameters`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143125380` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime` · TD `0x143aa3860` · 3 RTTI vftables, 40 slots · flags: rtti-only, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupParameters_GFP` | 0 | -1 | 0 | 10 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_GroupParameters_In`<br>`tegerBasedImpl<class`<br>`CryptoPP::`<br>`ModExpPrecomputation,`<br>`class CryptoPP::`<br>`DL_FixedBasePrecomputationImpl<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 9 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_GroupParametersImpl<`<br>`class CryptoPP::`<br>`ModExpPrecomputation,`<br>`class CryptoPP::`<br>`DL_FixedBasePrecomputationImpl<`<br>`class CryptoPP::`<br>`Integer>, class`<br>`CryptoPP::`<br>`DL_GroupParameters_IntegerBased>` | 0 | -1 | 0 | 8 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_GroupParameters_IntegerBased` | 0 | -1 | 0 | 7 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`DL_GroupParameters<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 6 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`DL_GroupParameters<`<br>`class CryptoPP::`<br>`Integer>` | 8 | -1 | 0 | 4 | 64 | - |
| 8 | `CryptoPP::`<br>`CryptoParameters` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 11 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x143125380` · subobject +0x0 · 8 slots

COL `0x1432d62d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d090` | `FUN_14232d090` | - |
| 1 | `0x142375f80` | `FUN_142375f80` | - |
| 2 | `0x142376700` | `FUN_142376700` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x14233a510` | `FUN_14233a510` | - |
| 5 | `0x142347f30` | `FUN_142347f30` | - |
| 6 | `0x142339ee0` | `FUN_142339ee0` | - |
| 7 | `0x142339da0` | `FUN_142339da0` | - |

### Vftable `0x1431253c8` · subobject +0x8 · 21 slots

COL `0x1432d63b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377930` | `FUN_142377930` | - |
| 1 | `0x14233cce0` | `FUN_14233cce0` | - |
| 2 | `0x142348200` | `FUN_142348200` | - |
| 3 | `0x142336fa0` | `FUN_142336fa0` | - |
| 4 | `0x142337130` | `FUN_142337130` | - |
| 5 | `0x14233a250` | `FUN_14233a250` | - |
| 6 | `0x142339770` | `FUN_142339770` | - |
| 7 | `0x14232d600` | `FUN_14232d600` | - |
| 8 | `0x14233cd50` | `FUN_14233cd50` | - |
| 9 | `0x142377f20` | `FUN_142377f20` | - |
| 10 | `0x14233a110` | `FUN_14233a110` | - |
| 11 | `0x142339930` | `FUN_142339930` | - |
| 12 | `0x142339ec0` | `FUN_142339ec0` | - |
| 13 | `0x142336730` | `FUN_142336730` | - |
| 14 | `0x1423768c0` | `FUN_1423768c0` | - |
| 15 | `0x1423353e0` | `FUN_1423353e0` | - |
| 16 | `0x14237ae80` | `FUN_14237ae80` | - |
| 17 | `0x14237aa70` | `FUN_14237aa70` | - |
| 18 | `0x142337350` | `FUN_142337350` | - |
| 19 | `0x142340320` | `FUN_142340320` | - |
| 20 | `0x142379250` | `FUN_142379250` | - |

### Vftable `0x143125478` · subobject +0xd8 · 11 slots

COL `0x1432d63d8` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bb74` | `FUN_14232bb74` | - |
| 1 | `0x14233e940` | `FUN_14233e940` | - |
| 2 | `0x14232faf8` | `FUN_14232faf8` | - |
| 3 | `0x14234cf9c` | `FUN_14234cf9c` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a2c` | `FUN_142346a2c` | - |
| 6 | `0x14234061c` | `FUN_14234061c` | - |
| 7 | `0x14234c674` | `FUN_14234c674` | - |
| 8 | `0x1423430ac` | `FUN_1423430ac` | - |
| 9 | `0x142340edc` | `FUN_142340edc` | - |
| 10 | `0x142346ffc` | `FUN_142346ffc` | - |

## CryptoPP::DL_GroupParameters_IntegerBasedImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParameters_IntegerBasedImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>>` · TD `0x143aa17a0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_GroupParametersImpl<class CryptoPP::EcPrecomputation<class CryptoPP::EC2N>, class CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::EC2NPoint>, class CryptoPP::DL_GroupParameters<struct CryptoPP::EC2NPoint>>

**class** · size unknown · bases `CryptoPP::DL_GroupParameters<struct CryptoPP::EC2NPoint>`, `CryptoPP::CryptoParameters`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a168` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParametersImpl<class CryptoPP::EcPrecomputation<class CryptoPP::EC2N>, class CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::EC2NPoint>, class CryptoPP::DL_GroupParameters<struct CryptoPP::EC2NPoint>>` · TD `0x143aa44c0` · 2 RTTI vftables, 32 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupParameters<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `CryptoPP::`<br>`CryptoParameters` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 5 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x14312a168` · subobject +0x0 · 21 slots

COL `0x1432d80a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423394d0` | `FUN_1423394d0` | - |
| 1 | `0x14233cc40` | `FUN_14233cc40` | - |
| 2 | `0x142348140` | `FUN_142348140` | - |
| 3 | `0x142336ec0` | `FUN_142336ec0` | - |
| 4 | `0x142337010` | `FUN_142337010` | - |
| 5 | `0x14233a230` | `FUN_14233a230` | - |
| 6 | `0x142339720` | `FUN_142339720` | - |
| 7 | `0x14232d5b0` | `FUN_14232d5b0` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x142339f60` | `FUN_142339f60` | - |
| 11 | `0x142339810` | `FUN_142339810` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 17 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 20 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x14312a218` · subobject +0x128 · 11 slots

COL `0x1432d80c8` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b8f8` | `FUN_14232b8f8` | - |
| 1 | `0x14233cd58` | `FUN_14233cd58` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14234cdc0` | `FUN_14234cdc0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346e90` | `FUN_142346e90` | - |
| 6 | `0x142340d50` | `FUN_142340d50` | - |
| 7 | `0x14234c610` | `FUN_14234c610` | - |
| 8 | `0x142342f4c` | `FUN_142342f4c` | - |
| 9 | `0x142340da8` | `FUN_142340da8` | - |
| 10 | `0x142346ee8` | `FUN_142346ee8` | - |

## CryptoPP::DL_GroupParametersImpl<class CryptoPP::EcPrecomputation<class CryptoPP::ECP>, class CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::ECPPoint>, class CryptoPP::DL_GroupParameters<struct CryptoPP::ECPPoint>>

**class** · size unknown · bases `CryptoPP::DL_GroupParameters<struct CryptoPP::ECPPoint>`, `CryptoPP::CryptoParameters`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143129f40` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParametersImpl<class CryptoPP::EcPrecomputation<class CryptoPP::ECP>, class CryptoPP::DL_FixedBasePrecomputationImpl<struct CryptoPP::ECPPoint>, class CryptoPP::DL_GroupParameters<struct CryptoPP::ECPPoint>>` · TD `0x143aa43f0` · 2 RTTI vftables, 32 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupParameters<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `CryptoPP::`<br>`CryptoParameters` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 5 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x143129f40` · subobject +0x0 · 21 slots

COL `0x1432d7e98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423394d0` | `FUN_1423394d0` | - |
| 1 | `0x14233cc90` | `FUN_14233cc90` | - |
| 2 | `0x1423481a0` | `FUN_1423481a0` | - |
| 3 | `0x142336f30` | `FUN_142336f30` | - |
| 4 | `0x1423370a0` | `FUN_1423370a0` | - |
| 5 | `0x14233a240` | `FUN_14233a240` | - |
| 6 | `0x142339730` | `FUN_142339730` | - |
| 7 | `0x14232d5c0` | `FUN_14232d5c0` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 10 | `0x142339ff0` | `FUN_142339ff0` | - |
| 11 | `0x1423398a0` | `FUN_1423398a0` | - |
| 12 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 13 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 14 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 15 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 16 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 17 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 20 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x143129ff0` · subobject +0xe0 · 11 slots

COL `0x1432d7ec0` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b904` | `FUN_14232b904` | - |
| 1 | `0x14233d0f0` | `FUN_14233d0f0` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14234cec0` | `FUN_14234cec0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346e90` | `FUN_142346e90` | - |
| 6 | `0x142340d50` | `FUN_142340d50` | - |
| 7 | `0x14234c658` | `FUN_14234c658` | - |
| 8 | `0x142343010` | `FUN_142343010` | - |
| 9 | `0x142340e50` | `FUN_142340e50` | - |
| 10 | `0x142346f80` | `FUN_142346f80` | - |

## CryptoPP::DL_GroupParametersImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>, class CryptoPP::DL_GroupParameters_IntegerBased>

**class** · size 0xe0 (scan) · bases `CryptoPP::DL_GroupParameters_IntegerBased`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::DL_GroupParameters<class CryptoPP::Integer>>`, `CryptoPP::ASN1Object`, `CryptoPP::DL_GroupParameters<class CryptoPP::Integer>`, `CryptoPP::CryptoParameters`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x1431250c8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupParametersImpl<class CryptoPP::ModExpPrecomputation, class CryptoPP::DL_FixedBasePrecomputationImpl<class CryptoPP::Integer>, class CryptoPP::DL_GroupParameters_IntegerBased>` · TD `0x143aa37a0` · 3 RTTI vftables, 40 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_GroupParameters_IntegerBased` | 0 | -1 | 0 | 7 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`DL_GroupParameters<`<br>`class CryptoPP::`<br>`Integer>>` | 0 | -1 | 0 | 6 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_GroupParameters<`<br>`class CryptoPP::`<br>`Integer>` | 8 | -1 | 0 | 4 | 64 | - |
| 5 | `CryptoPP::`<br>`CryptoParameters` | 8 | -1 | 0 | 3 | 64 | - |
| 6 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 7 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 8 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x1431250c8` · subobject +0x0 · 8 slots

COL `0x1432d6140` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c1f0` | `FUN_14232c1f0` | - |
| 1 | `0x142375f80` | `FUN_142375f80` | - |
| 2 | `0x142376700` | `FUN_142376700` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 6 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 7 | `0x142377de0` | `FUN_142377de0` | - |

### Vftable `0x143125110` · subobject +0x8 · 21 slots

COL `0x1432d6168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377930` | `FUN_142377930` | - |
| 1 | `0x14233cce0` | `FUN_14233cce0` | - |
| 2 | `0x142348200` | `FUN_142348200` | - |
| 3 | `0x142336fa0` | `FUN_142336fa0` | - |
| 4 | `0x142337130` | `FUN_142337130` | - |
| 5 | `0x14233a250` | `FUN_14233a250` | - |
| 6 | `0x142339740` | `FUN_142339740` | - |
| 7 | `0x14232d5d0` | `FUN_14232d5d0` | - |
| 8 | `0x14233cd50` | `FUN_14233cd50` | - |
| 9 | `0x142377f20` | `FUN_142377f20` | - |
| 10 | `0x14233a110` | `FUN_14233a110` | - |
| 11 | `0x142339930` | `FUN_142339930` | - |
| 12 | `0x142339ec0` | `FUN_142339ec0` | - |
| 13 | `0x142336730` | `FUN_142336730` | - |
| 14 | `0x1423768c0` | `FUN_1423768c0` | - |
| 15 | `0x1423353e0` | `FUN_1423353e0` | - |
| 16 | `0x14237ae80` | `FUN_14237ae80` | - |
| 17 | `0x14237aa70` | `FUN_14237aa70` | - |
| 18 | `0x142337350` | `FUN_142337350` | - |
| 19 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 20 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x1431251c0` · subobject +0xd8 · 11 slots

COL `0x1432d6190` · cdOffset 4

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b910` | `FUN_14232b910` | - |
| 1 | `0x14233e990` | `FUN_14233e990` | - |
| 2 | `0x142330a70` | `FUN_142330a70` | - |
| 3 | `0x14234cf9c` | `FUN_14234cf9c` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a2c` | `FUN_142346a2c` | - |
| 6 | `0x14234061c` | `FUN_14234061c` | - |
| 7 | `0x14234c674` | `FUN_14234c674` | - |
| 8 | `0x1423430ac` | `FUN_1423430ac` | - |
| 9 | `0x142340edc` | `FUN_142340edc` | - |
| 10 | `0x142346ffc` | `FUN_142346ffc` | - |

## CryptoPP::DL_GroupPrecomputation<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable `0x143124f80` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupPrecomputation<class CryptoPP::Integer>` · TD `0x143aa3460` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk

### Vftable `0x143124f80` · subobject +0x0 · 6 slots

COL `0x1432d5b08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142341f30` | `FUN_142341f30` | - |
| 1 | `0x1423354a0` | `FUN_1423354a0` | - |
| 2 | `0x142335880` | `FUN_142335880` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## CryptoPP::DL_GroupPrecomputation<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable `0x143126218` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupPrecomputation<struct CryptoPP::EC2NPoint>` · TD `0x143aa4170` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk

### Vftable `0x143126218` · subobject +0x0 · 6 slots

COL `0x1432d7840` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142341f10` | `FUN_142341f10` | - |
| 1 | `0x142335400` | `FUN_142335400` | - |
| 2 | `0x1423357e0` | `FUN_1423357e0` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## CryptoPP::DL_GroupPrecomputation<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable `0x143126388` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_GroupPrecomputation<struct CryptoPP::ECPPoint>` · TD `0x143aa4320` · 1 RTTI vftables, 6 slots · flags: rtti-only, template-instantiation, nested-class, sdk

### Vftable `0x143126388` · subobject +0x0 · 6 slots

COL `0x1432d7b00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142341f20` | `FUN_142341f20` | - |
| 1 | `0x142335450` | `FUN_142335450` | - |
| 2 | `0x142335830` | `FUN_142335830` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 5 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

## CryptoPP::DL_Key<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Key<class CryptoPP::Integer>` · TD `0x143aa3958` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_Key<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Key<struct CryptoPP::EC2NPoint>` · TD `0x143aa4648` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_Key<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_Key<struct CryptoPP::ECPPoint>` · TD `0x143aa4590` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_KeyAgreementAlgorithm<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyAgreementAlgorithm<class CryptoPP::Integer>` · TD `0x143aa3d00` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>

**class** · size unknown · bases `CryptoPP::DL_KeyAgreementAlgorithm<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b628` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>` · TD `0x143aa3d50` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_KeyAgreementAlgorithm<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b628` · subobject +0x0 · 2 slots

COL `0x1432d7230` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232daf0` | `FUN_14232daf0` | - |
| 1 | `0x14232dba0` | `FUN_14232dba0` | - |

## CryptoPP::DL_KeyDerivationAlgorithm<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyDerivationAlgorithm<class CryptoPP::Integer>` · TD `0x143aa93f0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>

**class** · size unknown · bases `CryptoPP::DL_KeyDerivationAlgorithm<class CryptoPP::Integer>` (RTTI) · namespace `CryptoPP` · vftable `0x1431302c0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>` · TD `0x143aa9fe0` · 1 RTTI vftables, 2 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_KeyDerivationAlgorithm<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x1431302c0` · subobject +0x0 · 2 slots

COL `0x1432de048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423789a0` | `FUN_1423789a0` | - |
| 1 | `0x142376b90` | `FUN_142376b90` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_DSA, class CryptoPP::OID>

**class** · size 0x150 (scan) · bases `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143125918` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_DSA, class CryptoPP::OID>` · TD `0x143aa3ad0` · 3 RTTI vftables, 23 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PKCS8PrivateKey` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`PrivateKey` | 8 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 6 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 7 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x143125918` · subobject +0x0 · 11 slots

COL `0x1432d7048` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c390` | `FUN_14232c390` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339610` | `FUN_142339610` | - |
| 5 | `0x142332230` | `FUN_142332230` | - |
| 6 | `0x142335d90` | `FUN_142335d90` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x143125978` · subobject +0x8 · 1 slots

COL `0x1432d7070` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423394d0` | `FUN_1423394d0` | - |

### Vftable `0x143125988` · subobject +0x148 · 11 slots

COL `0x1432d7098` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b954` | `FUN_14232b954` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a5c` | `FUN_142346a5c` | - |
| 6 | `0x14234064c` | `FUN_14234064c` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>, class CryptoPP::OID>

**class** · size 0x210 (scan) · bases `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312aab0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>, class CryptoPP::OID>` · TD `0x143aa4830` · 3 RTTI vftables, 23 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PKCS8PrivateKey` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`PrivateKey` | 8 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 6 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 7 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312aab0` · subobject +0x0 · 11 slots

COL `0x1432d8d98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c2f0` | `FUN_14232c2f0` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x1423395d0` | `FUN_1423395d0` | - |
| 5 | `0x1423321f0` | `FUN_1423321f0` | - |
| 6 | `0x142335d50` | `FUN_142335d50` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312ab10` · subobject +0x8 · 1 slots

COL `0x1432d8dc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423394d0` | `FUN_1423394d0` | - |

### Vftable `0x14312ab20` · subobject +0x208 · 11 slots

COL `0x1432d8de8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b93c` | `FUN_14232b93c` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a8c` | `FUN_142346a8c` | - |
| 6 | `0x14234067c` | `FUN_14234067c` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>, class CryptoPP::OID>

**class** · size 0x1c8 (scan) · bases `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a8e0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>, class CryptoPP::OID>` · TD `0x143aa47b0` · 3 RTTI vftables, 23 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PKCS8PrivateKey` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`PrivateKey` | 8 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 6 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 7 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312a8e0` · subobject +0x0 · 11 slots

COL `0x1432d8ad8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c340` | `FUN_14232c340` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x1423395f0` | `FUN_1423395f0` | - |
| 5 | `0x142332210` | `FUN_142332210` | - |
| 6 | `0x142335d70` | `FUN_142335d70` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312a940` · subobject +0x8 · 1 slots

COL `0x1432d8b00` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423394d0` | `FUN_1423394d0` | - |

### Vftable `0x14312a950` · subobject +0x1c0 · 11 slots

COL `0x1432d8b28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b948` | `FUN_14232b948` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a74` | `FUN_142346a74` | - |
| 6 | `0x142340664` | `FUN_142340664` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_GFP, class CryptoPP::OID>

**class** · size 0x150 (scan) · bases `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312f4b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_GFP, class CryptoPP::OID>` · TD `0x143aa83d0` · 3 RTTI vftables, 23 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PKCS8PrivateKey` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`PrivateKey` | 8 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 6 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 7 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312f4b0` · subobject +0x0 · 11 slots

COL `0x1432dd940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374ad0` | `FUN_142374ad0` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377d40` | `FUN_142377d40` | - |
| 5 | `0x142376190` | `FUN_142376190` | - |
| 6 | `0x1423767c0` | `FUN_1423767c0` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312f510` · subobject +0x8 · 1 slots

COL `0x1432dd968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423394d0` | `FUN_1423394d0` | - |

### Vftable `0x14312f520` · subobject +0x148 · 11 slots

COL `0x1432dd990` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423748cc` | `FUN_1423748cc` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a5c` | `FUN_142346a5c` | - |
| 6 | `0x14234064c` | `FUN_14234064c` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, class CryptoPP::OID>

**class** · size 0x150 (scan) · bases `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312fee0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, class CryptoPP::OID>` · TD `0x143aa85a0` · 3 RTTI vftables, 23 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PKCS8PrivateKey` | 0 | -1 | 0 | 6 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`PrivateKey` | 8 | -1 | 0 | 3 | 64 | - |
| 5 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 8 | -1 | 0 | 2 | 64 | - |
| 6 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 7 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312fee0` · subobject +0x0 · 11 slots

COL `0x1432deb30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374b20` | `FUN_142374b20` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377d60` | `FUN_142377d60` | - |
| 5 | `0x1423761b0` | `FUN_1423761b0` | - |
| 6 | `0x1423767e0` | `FUN_1423767e0` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312ff40` · subobject +0x8 · 1 slots

COL `0x1432deb58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423394d0` | `FUN_1423394d0` | - |

### Vftable `0x14312ff50` · subobject +0x148 · 11 slots

COL `0x1432deb80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423748d8` | `FUN_1423748d8` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a5c` | `FUN_142346a5c` | - |
| 6 | `0x14234064c` | `FUN_14234064c` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_DSA, class CryptoPP::OID>

**class** · size 0xf8 (scan) · bases `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143125670` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_DSA, class CryptoPP::OID>` · TD `0x143aa3a00` · 2 RTTI vftables, 20 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`X509PublicKey` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::PublicKey` | 8 | -1 | 0 | 2 | 64 | - |
| 5 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 6 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x143125670` · subobject +0x0 · 9 slots

COL `0x1432d6f58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c460` | `FUN_14232c460` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339670` | `FUN_142339670` | - |
| 5 | `0x142332290` | `FUN_142332290` | - |
| 6 | `0x142335df0` | `FUN_142335df0` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x1431256c0` · subobject +0xf0 · 11 slots

COL `0x1432d6f80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b978` | `FUN_14232b978` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346aec` | `FUN_142346aec` | - |
| 6 | `0x1423406dc` | `FUN_1423406dc` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>, class CryptoPP::OID>

**class** · size 0x1b8 (scan) · bases `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a538` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>, class CryptoPP::OID>` · TD `0x143aa4690` · 2 RTTI vftables, 20 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`X509PublicKey` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::PublicKey` | 8 | -1 | 0 | 2 | 64 | - |
| 5 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 6 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x14312a538` · subobject +0x0 · 9 slots

COL `0x1432d8600` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c3e0` | `FUN_14232c3e0` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339630` | `FUN_142339630` | - |
| 5 | `0x142332250` | `FUN_142332250` | - |
| 6 | `0x142335db0` | `FUN_142335db0` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x14312a588` · subobject +0x1b0 · 11 slots

COL `0x1432d8628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b960` | `FUN_14232b960` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346ac8` | `FUN_142346ac8` | - |
| 6 | `0x1423406b8` | `FUN_1423406b8` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>, class CryptoPP::OID>

**class** · size 0x170 (scan) · bases `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a390` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>, class CryptoPP::OID>` · TD `0x143aa45d0` · 2 RTTI vftables, 20 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`X509PublicKey` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::PublicKey` | 8 | -1 | 0 | 2 | 64 | - |
| 5 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 6 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x14312a390` · subobject +0x0 · 9 slots

COL `0x1432d8350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232c420` | `FUN_14232c420` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339650` | `FUN_142339650` | - |
| 5 | `0x142332270` | `FUN_142332270` | - |
| 6 | `0x142335dd0` | `FUN_142335dd0` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x14312a3e0` · subobject +0x168 · 11 slots

COL `0x1432d8378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b96c` | `FUN_14232b96c` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346abc` | `FUN_142346abc` | - |
| 6 | `0x1423406ac` | `FUN_1423406ac` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_GFP, class CryptoPP::OID>

**class** · size 0xf8 (scan) · bases `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312f208` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_GFP, class CryptoPP::OID>` · TD `0x143aa8300` · 2 RTTI vftables, 20 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`X509PublicKey` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::PublicKey` | 8 | -1 | 0 | 2 | 64 | - |
| 5 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 6 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x14312f208` · subobject +0x0 · 9 slots

COL `0x1432dd850` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374b70` | `FUN_142374b70` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377d80` | `FUN_142377d80` | - |
| 5 | `0x1423761d0` | `FUN_1423761d0` | - |
| 6 | `0x142376800` | `FUN_142376800` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x14312f258` · subobject +0xf0 · 11 slots

COL `0x1432dd878` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423748e4` | `FUN_1423748e4` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346aec` | `FUN_142346aec` | - |
| 6 | `0x1423406dc` | `FUN_1423406dc` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, class CryptoPP::OID>

**class** · size 0xf8 (scan) · bases `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312fb80` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, class CryptoPP::OID>` · TD `0x143aa84b0` · 2 RTTI vftables, 20 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`X509PublicKey` | 0 | -1 | 0 | 5 | 64 | - |
| 2 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `CryptoPP::`<br>`ASN1Object` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::PublicKey` | 8 | -1 | 0 | 2 | 64 | - |
| 5 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 8 | 4 | 1 | 80 | - |
| 6 | `CryptoPP::`<br>`NameValuePairs` | 0 | 8 | 4 | 0 | 64 | - |

### Vftable `0x14312fb80` · subobject +0x0 · 9 slots

COL `0x1432dea40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374bb0` | `FUN_142374bb0` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377da0` | `FUN_142377da0` | - |
| 5 | `0x1423761f0` | `FUN_1423761f0` | - |
| 6 | `0x142376820` | `FUN_142376820` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x14312fbd0` · subobject +0xf0 · 11 slots

COL `0x1432dea68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423748f0` | `FUN_1423748f0` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346aec` | `FUN_142346aec` | - |
| 6 | `0x1423406dc` | `FUN_1423406dc` | - |
| 7 | `0x14234c700` | `FUN_14234c700` | - |
| 8 | `0x142343440` | `FUN_142343440` | - |
| 9 | `0x1423411d0` | `FUN_1423411d0` | - |
| 10 | `0x1423472e0` | `FUN_1423472e0` | - |

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>` · TD `0x143aaa2c0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>` · TD `0x143aaab00` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>` · TD `0x143aa8990` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>` · TD `0x143aa95a0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>, class CryptoPP::DSA2<class CryptoPP::SHA1>>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>, class CryptoPP::DSA2<class CryptoPP::SHA1>>>` · TD `0x143aa6ca0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>, struct CryptoPP::ECDSA<class CryptoPP::EC2N, class CryptoPP::SHA256>>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>, struct CryptoPP::ECDSA<class CryptoPP::EC2N, class CryptoPP::SHA256>>>` · TD `0x143aa4e30` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>, struct CryptoPP::ECDSA<class CryptoPP::ECP, class CryptoPP::SHA256>>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>, struct CryptoPP::ECDSA<class CryptoPP::ECP, class CryptoPP::SHA256>>>` · TD `0x143aa5de0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>` · TD `0x143aa8f70` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>` · TD `0x143aa9b70` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_DSA>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_DSA>>` · TD `0x143aa72a0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::EC2N>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::EC2N>>` · TD `0x143aa5640` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::ECP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::ECP>>` · TD `0x143aa65f0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_DecryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>` · TD `0x143aaa520` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_EncryptorBase<class CryptoPP::Integer>, struct CryptoPP::DL_CryptoSchemeOptions<struct CryptoPP::DLIES<struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>, 1>, struct CryptoPP::DL_CryptoKeys_GFP, class CryptoPP::DL_KeyAgreementAlgorithm_DH<class CryptoPP::Integer, struct CryptoPP::EnumToType<enum CryptoPP::CofactorMultiplicationOption, 0>>, class CryptoPP::DL_KeyDerivationAlgorithm_P1363<class CryptoPP::Integer, 1, class CryptoPP::P1363_KDF2<class CryptoPP::SHA1>>, class CryptoPP::DL_EncryptionAlgorithm_Xor<class CryptoPP::HMAC<class CryptoPP::SHA1>, 1>>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>>` · TD `0x143aaad60` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>` · TD `0x143aa8b50` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>` · TD `0x143aa9760` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>, class CryptoPP::DSA2<class CryptoPP::SHA1>>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>, class CryptoPP::DSA2<class CryptoPP::SHA1>>>` · TD `0x143aa6e50` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>, struct CryptoPP::ECDSA<class CryptoPP::EC2N, class CryptoPP::SHA256>>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>, struct CryptoPP::ECDSA<class CryptoPP::EC2N, class CryptoPP::SHA256>>>` · TD `0x143aa5060` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>, struct CryptoPP::ECDSA<class CryptoPP::ECP, class CryptoPP::SHA256>>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>, struct CryptoPP::ECDSA<class CryptoPP::ECP, class CryptoPP::SHA256>>>` · TD `0x143aa6010` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>` · TD `0x143aa9130` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1, int>, struct CryptoPP::DL_SignatureKeys_GFP, class CryptoPP::DL_Algorithm_NR<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_NR, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>>` · TD `0x143aa9d30` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_DSA>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<class CryptoPP::Integer>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DSA2<class CryptoPP::SHA1>, struct CryptoPP::DL_Keys_DSA, class CryptoPP::DL_Algorithm_GDSA<class CryptoPP::Integer>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA1>, class CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_DSA>>` · TD `0x143aa73f0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::EC2N>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::EC2N>>` · TD `0x143aa5810` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::ECP>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_VerifierBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PublicKey_EC<class CryptoPP::ECP>>` · TD `0x143aa67b0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_PrivateKey<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey<class CryptoPP::Integer>` · TD `0x143aa1e90` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>` · TD `0x143aa22c0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>` · TD `0x143aa2200` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>

**class** · size unknown · bases `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>>`, `CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_Key<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312ad80` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>` · TD `0x143aa4900` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`EC2N>>` | 0 | -1 | 0 | 10 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 5 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 11 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x14312ad80` · subobject +0x0 · 4 slots

COL `0x1432d8f58` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339530` | `FUN_142339530` | - |
| 1 | `0x14232d550` | `FUN_14232d550` | - |
| 2 | `0x14233a960` | `FUN_14233a960` | - |
| 3 | `0x142347ff0` | `FUN_142347ff0` | - |

### Vftable `0x14312ada8` · subobject +0x8 · 11 slots

COL `0x1432d9030` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b9cc` | `FUN_14232b9cc` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x1423395d0` | `FUN_1423395d0` | - |
| 5 | `0x1423321f0` | `FUN_1423321f0` | - |
| 6 | `0x142335d50` | `FUN_142335d50` | - |
| 7 | `0x1423323b0` | `FUN_1423323b0` | - |
| 8 | `0x142335eb0` | `FUN_142335eb0` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312ae08` · subobject +0x10 · 1 slots

COL `0x1432d9058` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142338180` | `FUN_142338180` | - |

### Vftable `0x14312ae18` · subobject +0x238 · 11 slots

COL `0x1432d9080` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b9d8` | `FUN_14232b9d8` | - |
| 1 | `0x14233e1a0` | `FUN_14233e1a0` | - |
| 2 | `0x14232ff80` | `FUN_14232ff80` | - |
| 3 | `0x14234d070` | `FUN_14234d070` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a98` | `FUN_142346a98` | - |
| 6 | `0x142340688` | `FUN_142340688` | - |
| 7 | `0x14234c6a0` | `FUN_14234c6a0` | - |
| 8 | `0x142343140` | `FUN_142343140` | - |
| 9 | `0x142340f60` | `FUN_142340f60` | - |
| 10 | `0x142347070` | `FUN_142347070` | - |

## CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>

**class** · size unknown · bases `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>>`, `CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_Key<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312ac80` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>` · TD `0x143aa48b0` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`ECP>>` | 0 | -1 | 0 | 10 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 5 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 11 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x14312ac80` · subobject +0x0 · 4 slots

COL `0x1432d8e10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339540` | `FUN_142339540` | - |
| 1 | `0x14232d560` | `FUN_14232d560` | - |
| 2 | `0x14233a970` | `FUN_14233a970` | - |
| 3 | `0x142348000` | `FUN_142348000` | - |

### Vftable `0x14312aca8` · subobject +0x8 · 11 slots

COL `0x1432d8ee0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b9e4` | `FUN_14232b9e4` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x1423395f0` | `FUN_1423395f0` | - |
| 5 | `0x142332210` | `FUN_142332210` | - |
| 6 | `0x142335d70` | `FUN_142335d70` | - |
| 7 | `0x142332630` | `FUN_142332630` | - |
| 8 | `0x142335f80` | `FUN_142335f80` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312ad08` · subobject +0x10 · 1 slots

COL `0x1432d8f08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423383f0` | `FUN_1423383f0` | - |

### Vftable `0x14312ad18` · subobject +0x1f0 · 11 slots

COL `0x1432d8f30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b9f0` | `FUN_14232b9f0` | - |
| 1 | `0x14233e1e0` | `FUN_14233e1e0` | - |
| 2 | `0x14232ffa0` | `FUN_14232ffa0` | - |
| 3 | `0x14234d190` | `FUN_14234d190` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a80` | `FUN_142346a80` | - |
| 6 | `0x142340670` | `FUN_142340670` | - |
| 7 | `0x14234c6b0` | `FUN_14234c6b0` | - |
| 8 | `0x142343180` | `FUN_142343180` | - |
| 9 | `0x142340fa0` | `FUN_142340fa0` | - |
| 10 | `0x1423470b0` | `FUN_1423470b0` | - |

## CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>

**class** · size unknown · bases `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_DSA>`, `CryptoPP::DL_PrivateKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_DSA, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143125ae8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>` · TD `0x143aa3a70` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA>` | 0 | -1 | 0 | 10 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 5 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 11 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x143125ae8` · subobject +0x0 · 4 slots

COL `0x1432d69a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339550` | `FUN_142339550` | - |
| 1 | `0x14232d570` | `FUN_14232d570` | - |
| 2 | `0x14233a980` | `FUN_14233a980` | - |
| 3 | `0x142348010` | `FUN_142348010` | - |

### Vftable `0x143125b10` · subobject +0x8 · 11 slots

COL `0x1432d6d10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b9fc` | `FUN_14232b9fc` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339610` | `FUN_142339610` | - |
| 5 | `0x142332230` | `FUN_142332230` | - |
| 6 | `0x142335d90` | `FUN_142335d90` | - |
| 7 | `0x1423323a0` | `FUN_1423323a0` | - |
| 8 | `0x142335ea0` | `FUN_142335ea0` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x143125b70` · subobject +0x10 · 1 slots

COL `0x1432d6d38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142338660` | `FUN_142338660` | - |

### Vftable `0x143125b80` · subobject +0x178 · 11 slots

COL `0x1432d6d60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba08` | `FUN_14232ba08` | - |
| 1 | `0x14233e220` | `FUN_14233e220` | - |
| 2 | `0x14232ffc0` | `FUN_14232ffc0` | - |
| 3 | `0x14234d2b0` | `FUN_14234d2b0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a68` | `FUN_142346a68` | - |
| 6 | `0x142340658` | `FUN_142340658` | - |
| 7 | `0x14234c6c0` | `FUN_14234c6c0` | - |
| 8 | `0x1423431c0` | `FUN_1423431c0` | - |
| 9 | `0x142340fe0` | `FUN_142340fe0` | - |
| 10 | `0x1423470f0` | `FUN_1423470f0` | - |

## CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>

**class** · size unknown · bases `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_GFP>`, `CryptoPP::DL_PrivateKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_GFP, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312f680` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP>` · TD `0x143aa8370` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>` | 0 | -1 | 0 | 10 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 5 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 11 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x14312f680` · subobject +0x0 · 4 slots

COL `0x1432dc6d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377cf0` | `FUN_142377cf0` | - |
| 1 | `0x142375140` | `FUN_142375140` | - |
| 2 | `0x1423780b0` | `FUN_1423780b0` | - |
| 3 | `0x1423790a0` | `FUN_1423790a0` | - |

### Vftable `0x14312f6a8` · subobject +0x8 · 11 slots

COL `0x1432dc8f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14237492c` | `FUN_14237492c` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377d40` | `FUN_142377d40` | - |
| 5 | `0x142376190` | `FUN_142376190` | - |
| 6 | `0x1423767c0` | `FUN_1423767c0` | - |
| 7 | `0x142376210` | `FUN_142376210` | - |
| 8 | `0x142376840` | `FUN_142376840` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312f708` · subobject +0x10 · 1 slots

COL `0x1432dc918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423770a0` | `FUN_1423770a0` | - |

### Vftable `0x14312f718` · subobject +0x178 · 11 slots

COL `0x1432dc940` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374938` | `FUN_142374938` | - |
| 1 | `0x142378180` | `FUN_142378180` | - |
| 2 | `0x1423755c0` | `FUN_1423755c0` | - |
| 3 | `0x14237a6b0` | `FUN_14237a6b0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a68` | `FUN_142346a68` | - |
| 6 | `0x142340658` | `FUN_142340658` | - |
| 7 | `0x142379b00` | `FUN_142379b00` | - |
| 8 | `0x1423789c0` | `FUN_1423789c0` | - |
| 9 | `0x142378490` | `FUN_142378490` | - |
| 10 | `0x142378f00` | `FUN_142378f00` | - |

## CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>

**class** · size unknown · bases `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>`, `CryptoPP::DL_PrivateKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x1431300b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>` · TD `0x143aa8530` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GF`<br>`P_DefaultSafePrime>` | 0 | -1 | 0 | 10 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_GF`<br>`P_DefaultSafePrime,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 5 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 11 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x1431300b0` · subobject +0x0 · 4 slots

COL `0x1432dcbd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377d00` | `FUN_142377d00` | - |
| 1 | `0x142375150` | `FUN_142375150` | - |
| 2 | `0x1423780c0` | `FUN_1423780c0` | - |
| 3 | `0x1423790b0` | `FUN_1423790b0` | - |

### Vftable `0x1431300d8` · subobject +0x8 · 11 slots

COL `0x1432dcdf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374944` | `FUN_142374944` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377d60` | `FUN_142377d60` | - |
| 5 | `0x1423761b0` | `FUN_1423761b0` | - |
| 6 | `0x1423767e0` | `FUN_1423767e0` | - |
| 7 | `0x142376220` | `FUN_142376220` | - |
| 8 | `0x142376850` | `FUN_142376850` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x143130138` · subobject +0x10 · 1 slots

COL `0x1432dce18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423772f0` | `FUN_1423772f0` | - |

### Vftable `0x143130148` · subobject +0x178 · 11 slots

COL `0x1432dce40` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374950` | `FUN_142374950` | - |
| 1 | `0x1423781c0` | `GetVoidValueCx13Ec2n` | - |
| 2 | `0x1423755e0` | `FUN_1423755e0` | - |
| 3 | `0x14237a7d0` | `FUN_14237a7d0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a68` | `FUN_142346a68` | - |
| 6 | `0x142340658` | `FUN_142340658` | - |
| 7 | `0x142379b10` | `FUN_142379b10` | - |
| 8 | `0x142378a00` | `FUN_142378a00` | - |
| 9 | `0x1423784d0` | `FUN_1423784d0` | - |
| 10 | `0x142378f40` | `FUN_142378f40` | - |

## CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>, struct CryptoPP::ECDSA<class CryptoPP::EC2N, class CryptoPP::SHA256>>

**class** · size unknown · bases `CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>`, `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>>`, `CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_Key<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312afe0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>, struct CryptoPP::ECDSA<class CryptoPP::EC2N, class CryptoPP::SHA256>>` · TD `0x143aa4b60` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKey_EC<`<br>`class CryptoPP::`<br>`EC2N>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PrivateKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`EC2N>>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 8 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 9 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 10 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 11 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 12 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x14312afe0` · subobject +0x0 · 4 slots

COL `0x1432d93a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339530` | `FUN_142339530` | - |
| 1 | `0x14232d550` | `FUN_14232d550` | - |
| 2 | `0x14233a960` | `FUN_14233a960` | - |
| 3 | `0x142347ff0` | `FUN_142347ff0` | - |

### Vftable `0x14312b008` · subobject +0x8 · 11 slots

COL `0x1432d9478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba14` | `FUN_14232ba14` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x1423395d0` | `FUN_1423395d0` | - |
| 5 | `0x1423321f0` | `FUN_1423321f0` | - |
| 6 | `0x142335d50` | `FUN_142335d50` | - |
| 7 | `0x1423323b0` | `FUN_1423323b0` | - |
| 8 | `0x142335eb0` | `FUN_142335eb0` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312b068` · subobject +0x10 · 1 slots

COL `0x1432d94a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423388d0` | `FUN_1423388d0` | - |

### Vftable `0x14312b078` · subobject +0x238 · 11 slots

COL `0x1432d94c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba20` | `FUN_14232ba20` | - |
| 1 | `0x14233e1a0` | `FUN_14233e1a0` | - |
| 2 | `0x14232ff80` | `FUN_14232ff80` | - |
| 3 | `0x14234d070` | `FUN_14234d070` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a98` | `FUN_142346a98` | - |
| 6 | `0x142340688` | `FUN_142340688` | - |
| 7 | `0x14234c6a0` | `FUN_14234c6a0` | - |
| 8 | `0x142343140` | `FUN_142343140` | - |
| 9 | `0x142340f60` | `FUN_142340f60` | - |
| 10 | `0x142347070` | `FUN_142347070` | - |

## CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>, struct CryptoPP::ECDSA<class CryptoPP::ECP, class CryptoPP::SHA256>>

**class** · size unknown · bases `CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>`, `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>>`, `CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_Key<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312aee0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>, struct CryptoPP::ECDSA<class CryptoPP::ECP, class CryptoPP::SHA256>>` · TD `0x143aa4ab0` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKey_EC<`<br>`class CryptoPP::`<br>`ECP>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PrivateKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`ECP>>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 8 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 9 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 10 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 11 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 12 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x14312aee0` · subobject +0x0 · 4 slots

COL `0x1432d9248` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339540` | `FUN_142339540` | - |
| 1 | `0x14232d560` | `FUN_14232d560` | - |
| 2 | `0x14233a970` | `FUN_14233a970` | - |
| 3 | `0x142348000` | `FUN_142348000` | - |

### Vftable `0x14312af08` · subobject +0x8 · 11 slots

COL `0x1432d9328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba2c` | `FUN_14232ba2c` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x1423395f0` | `FUN_1423395f0` | - |
| 5 | `0x142332210` | `FUN_142332210` | - |
| 6 | `0x142335d70` | `FUN_142335d70` | - |
| 7 | `0x142332630` | `FUN_142332630` | - |
| 8 | `0x142335f80` | `FUN_142335f80` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312af68` · subobject +0x10 · 1 slots

COL `0x1432d9350` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142338c90` | `FUN_142338c90` | - |

### Vftable `0x14312af78` · subobject +0x1f0 · 11 slots

COL `0x1432d9378` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba38` | `FUN_14232ba38` | - |
| 1 | `0x14233e1e0` | `FUN_14233e1e0` | - |
| 2 | `0x14232ffa0` | `FUN_14232ffa0` | - |
| 3 | `0x14234d190` | `FUN_14234d190` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a80` | `FUN_142346a80` | - |
| 6 | `0x142340670` | `FUN_142340670` | - |
| 7 | `0x14234c6b0` | `FUN_14234c6b0` | - |
| 8 | `0x142343180` | `FUN_142343180` | - |
| 9 | `0x142340fa0` | `FUN_142340fa0` | - |
| 10 | `0x1423470b0` | `FUN_1423470b0` | - |

## CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>, class CryptoPP::DSA2<class CryptoPP::SHA1>>

**class** · size unknown · bases `CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>`, `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_DSA>`, `CryptoPP::DL_PrivateKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_DSA, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143125be8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_GFP<class CryptoPP::DL_GroupParameters_DSA>, class CryptoPP::DSA2<class CryptoPP::SHA1>>` · TD `0x143aa3b40` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKey_GFP<`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PrivateKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 8 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 9 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 10 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 11 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 12 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x143125be8` · subobject +0x0 · 4 slots

COL `0x1432d6d88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339550` | `FUN_142339550` | - |
| 1 | `0x14232d570` | `FUN_14232d570` | - |
| 2 | `0x14233a980` | `FUN_14233a980` | - |
| 3 | `0x142348010` | `FUN_142348010` | - |

### Vftable `0x143125c10` · subobject +0x8 · 11 slots

COL `0x1432d6e68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba44` | `FUN_14232ba44` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339610` | `FUN_142339610` | - |
| 5 | `0x142332230` | `FUN_142332230` | - |
| 6 | `0x142335d90` | `FUN_142335d90` | - |
| 7 | `0x1423323a0` | `FUN_1423323a0` | - |
| 8 | `0x142335ea0` | `FUN_142335ea0` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x143125c70` · subobject +0x10 · 1 slots

COL `0x1432d6e90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339050` | `FUN_142339050` | - |

### Vftable `0x143125c80` · subobject +0x178 · 11 slots

COL `0x1432d6eb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba50` | `FUN_14232ba50` | - |
| 1 | `0x14233e220` | `FUN_14233e220` | - |
| 2 | `0x14232ffc0` | `FUN_14232ffc0` | - |
| 3 | `0x14234d2b0` | `FUN_14234d2b0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a68` | `FUN_142346a68` | - |
| 6 | `0x142340658` | `FUN_142340658` | - |
| 7 | `0x14234c6c0` | `FUN_14234c6c0` | - |
| 8 | `0x1423431c0` | `FUN_1423431c0` | - |
| 9 | `0x142340fe0` | `FUN_142340fe0` | - |
| 10 | `0x1423470f0` | `FUN_1423470f0` | - |

## CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_DSA>

**class** · size unknown · bases `CryptoPP::DL_PrivateKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_DSA, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x1431259e8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_DSA>` · TD `0x143aa18a0` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 4 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 8 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x1431259e8` · subobject +0x0 · 4 slots

COL `0x1432d6fa8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339550` | `FUN_142339550` | - |
| 1 | `0x14232d570` | `FUN_14232d570` | - |
| 2 | `0x14233a980` | `FUN_14233a980` | - |
| 3 | `0x142348010` | `FUN_142348010` | - |

### Vftable `0x143125a10` · subobject +0x8 · 11 slots

COL `0x1432d6fd0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b9b4` | `FUN_14232b9b4` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339610` | `FUN_142339610` | - |
| 5 | `0x142332230` | `FUN_142332230` | - |
| 6 | `0x142335d90` | `FUN_142335d90` | - |
| 7 | `0x1423323a0` | `FUN_1423323a0` | - |
| 8 | `0x142335ea0` | `FUN_142335ea0` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x143125a70` · subobject +0x10 · 1 slots

COL `0x1432d6ff8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142338660` | `FUN_142338660` | - |

### Vftable `0x143125a80` · subobject +0x178 · 11 slots

COL `0x1432d7020` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b9c0` | `FUN_14232b9c0` | - |
| 1 | `0x14233e220` | `FUN_14233e220` | - |
| 2 | `0x14232ffc0` | `FUN_14232ffc0` | - |
| 3 | `0x14234d2b0` | `FUN_14234d2b0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a68` | `FUN_142346a68` | - |
| 6 | `0x142340658` | `FUN_142340658` | - |
| 7 | `0x14234c6c0` | `FUN_14234c6c0` | - |
| 8 | `0x1423431c0` | `FUN_1423431c0` | - |
| 9 | `0x142340fe0` | `FUN_142340fe0` | - |
| 10 | `0x1423470f0` | `FUN_1423470f0` | - |

## CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>>

**class** · size unknown · bases `CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_Key<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312ab80` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>>` · TD `0x143aa1a50` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 4 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 8 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x14312ab80` · subobject +0x0 · 4 slots

COL `0x1432d8b50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339530` | `FUN_142339530` | - |
| 1 | `0x14232d550` | `FUN_14232d550` | - |
| 2 | `0x14233a960` | `FUN_14233a960` | - |
| 3 | `0x142347ff0` | `FUN_142347ff0` | - |

### Vftable `0x14312aba8` · subobject +0x8 · 11 slots

COL `0x1432d8d20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b984` | `FUN_14232b984` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x1423395d0` | `FUN_1423395d0` | - |
| 5 | `0x1423321f0` | `FUN_1423321f0` | - |
| 6 | `0x142335d50` | `FUN_142335d50` | - |
| 7 | `0x142332380` | `FUN_142332380` | - |
| 8 | `0x142335e80` | `FUN_142335e80` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312ac08` · subobject +0x10 · 1 slots

COL `0x1432d8d48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142338180` | `FUN_142338180` | - |

### Vftable `0x14312ac18` · subobject +0x238 · 11 slots

COL `0x1432d8d70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b990` | `FUN_14232b990` | - |
| 1 | `0x14233e1a0` | `FUN_14233e1a0` | - |
| 2 | `0x14232ff80` | `FUN_14232ff80` | - |
| 3 | `0x14234d070` | `FUN_14234d070` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a98` | `FUN_142346a98` | - |
| 6 | `0x142340688` | `FUN_142340688` | - |
| 7 | `0x14234c6a0` | `FUN_14234c6a0` | - |
| 8 | `0x142343140` | `FUN_142343140` | - |
| 9 | `0x142340f60` | `FUN_142340f60` | - |
| 10 | `0x142347070` | `FUN_142347070` | - |

## CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>>

**class** · size unknown · bases `CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_Key<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a9b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>>` · TD `0x143aa19e0` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 4 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 8 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x14312a9b0` · subobject +0x0 · 4 slots

COL `0x1432d8888` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339540` | `FUN_142339540` | - |
| 1 | `0x14232d560` | `FUN_14232d560` | - |
| 2 | `0x14233a970` | `FUN_14233a970` | - |
| 3 | `0x142348000` | `FUN_142348000` | - |

### Vftable `0x14312a9d8` · subobject +0x8 · 11 slots

COL `0x1432d8a60` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b99c` | `FUN_14232b99c` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x1423395f0` | `FUN_1423395f0` | - |
| 5 | `0x142332210` | `FUN_142332210` | - |
| 6 | `0x142335d70` | `FUN_142335d70` | - |
| 7 | `0x142332390` | `FUN_142332390` | - |
| 8 | `0x142335e90` | `FUN_142335e90` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312aa38` · subobject +0x10 · 1 slots

COL `0x1432d8a88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423383f0` | `FUN_1423383f0` | - |

### Vftable `0x14312aa48` · subobject +0x1f0 · 11 slots

COL `0x1432d8ab0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232b9a8` | `FUN_14232b9a8` | - |
| 1 | `0x14233e1e0` | `FUN_14233e1e0` | - |
| 2 | `0x14232ffa0` | `FUN_14232ffa0` | - |
| 3 | `0x14234d190` | `FUN_14234d190` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a80` | `FUN_142346a80` | - |
| 6 | `0x142340670` | `FUN_142340670` | - |
| 7 | `0x14234c6b0` | `FUN_14234c6b0` | - |
| 8 | `0x142343180` | `FUN_142343180` | - |
| 9 | `0x142340fa0` | `FUN_142340fa0` | - |
| 10 | `0x1423470b0` | `FUN_1423470b0` | - |

## CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_GFP>

**class** · size unknown · bases `CryptoPP::DL_PrivateKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_GFP, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312f580` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_GFP>` · TD `0x143aa7dc0` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 4 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 8 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x14312f580` · subobject +0x0 · 4 slots

COL `0x1432dd8a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377cf0` | `FUN_142377cf0` | - |
| 1 | `0x142375140` | `FUN_142375140` | - |
| 2 | `0x1423780b0` | `FUN_1423780b0` | - |
| 3 | `0x1423790a0` | `FUN_1423790a0` | - |

### Vftable `0x14312f5a8` · subobject +0x8 · 11 slots

COL `0x1432dd8c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423748fc` | `FUN_1423748fc` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377d40` | `FUN_142377d40` | - |
| 5 | `0x142376190` | `FUN_142376190` | - |
| 6 | `0x1423767c0` | `FUN_1423767c0` | - |
| 7 | `0x142376210` | `FUN_142376210` | - |
| 8 | `0x142376840` | `FUN_142376840` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x14312f608` · subobject +0x10 · 1 slots

COL `0x1432dd8f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423770a0` | `FUN_1423770a0` | - |

### Vftable `0x14312f618` · subobject +0x178 · 11 slots

COL `0x1432dd918` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374908` | `FUN_142374908` | - |
| 1 | `0x142378180` | `FUN_142378180` | - |
| 2 | `0x1423755c0` | `FUN_1423755c0` | - |
| 3 | `0x14237a6b0` | `FUN_14237a6b0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a68` | `FUN_142346a68` | - |
| 6 | `0x142340658` | `FUN_142340658` | - |
| 7 | `0x142379b00` | `FUN_142379b00` | - |
| 8 | `0x1423789c0` | `FUN_1423789c0` | - |
| 9 | `0x142378490` | `FUN_142378490` | - |
| 10 | `0x142378f00` | `FUN_142378f00` | - |

## CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>

**class** · size unknown · bases `CryptoPP::DL_PrivateKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::PKCS8PrivateKey, class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, class CryptoPP::OID>`, `CryptoPP::PKCS8PrivateKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PrivateKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PrivateKey`, `CryptoPP::GeneratableCryptoMaterial`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312ffb0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PrivateKeyImpl<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>` · TD `0x143aa7e90` · 4 RTTI vftables, 27 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PrivateKey<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`PKCS8PrivateKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_GF`<br>`P_DefaultSafePrime,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 7 | 64 | - |
| 4 | `CryptoPP::`<br>`PKCS8PrivateKey` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PrivateKey>` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::`<br>`PrivateKey` | 16 | -1 | 0 | 3 | 64 | - |
| 8 | `CryptoPP::`<br>`GeneratableCryptoMaterial` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 24 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 24 | 4 | 0 | 64 | - |

### Vftable `0x14312ffb0` · subobject +0x0 · 4 slots

COL `0x1432dea90` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377d00` | `FUN_142377d00` | - |
| 1 | `0x142375150` | `FUN_142375150` | - |
| 2 | `0x1423780c0` | `FUN_1423780c0` | - |
| 3 | `0x1423790b0` | `FUN_1423790b0` | - |

### Vftable `0x14312ffd8` · subobject +0x8 · 11 slots

COL `0x1432deab8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374914` | `FUN_142374914` | - |
| 1 | `0x14236d920` | `FUN_14236d920` | - |
| 2 | `0x14236ebf0` | `FUN_14236ebf0` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377d60` | `FUN_142377d60` | - |
| 5 | `0x1423761b0` | `FUN_1423761b0` | - |
| 6 | `0x1423767e0` | `FUN_1423767e0` | - |
| 7 | `0x142376220` | `FUN_142376220` | - |
| 8 | `0x142376850` | `FUN_142376850` | - |
| 9 | `0x14236e6f0` | `FUN_14236e6f0` | - |
| 10 | `0x14236f460` | `FUN_14236f460` | - |

### Vftable `0x143130038` · subobject +0x10 · 1 slots

COL `0x1432deae0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423772f0` | `FUN_1423772f0` | - |

### Vftable `0x143130048` · subobject +0x178 · 11 slots

COL `0x1432deb08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374920` | `FUN_142374920` | - |
| 1 | `0x1423781c0` | `GetVoidValueCx13Ec2n` | - |
| 2 | `0x1423755e0` | `FUN_1423755e0` | - |
| 3 | `0x14237a7d0` | `FUN_14237a7d0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346a68` | `FUN_142346a68` | - |
| 6 | `0x142340658` | `FUN_142340658` | - |
| 7 | `0x142379b10` | `FUN_142379b10` | - |
| 8 | `0x142378a00` | `FUN_142378a00` | - |
| 9 | `0x1423784d0` | `FUN_1423784d0` | - |
| 10 | `0x142378f40` | `FUN_142378f40` | - |

## CryptoPP::DL_PublicKey<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKey<class CryptoPP::Integer>` · TD `0x143aa1de0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>` · TD `0x143aa2140` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>` · TD `0x143aa2080` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_PublicKey_EC<class CryptoPP::EC2N>

**class** · size unknown · bases `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>>`, `CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_Key<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a7e0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKey_EC<class CryptoPP::EC2N>` · TD `0x143aa4760` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`EC2N>>` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PublicKey<struct`<br>`CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312a7e0` · subobject +0x0 · 8 slots

COL `0x1432d8768` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339560` | `FUN_142339560` | - |
| 1 | `0x14232d580` | `FUN_14232d580` | - |
| 2 | `0x14233a9a0` | `FUN_14233a9a0` | - |
| 3 | `0x142348020` | `FUN_142348020` | - |
| 4 | `0x1423371b0` | `FUN_1423371b0` | - |
| 5 | `0x142333270` | `FUN_142333270` | - |
| 6 | `0x14233aaa0` | `FUN_14233aaa0` | - |
| 7 | `0x14232d770` | `FUN_14232d770` | - |

### Vftable `0x14312a828` · subobject +0x8 · 9 slots

COL `0x1432d8838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232baa4` | `FUN_14232baa4` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339630` | `FUN_142339630` | - |
| 5 | `0x142332250` | `FUN_142332250` | - |
| 6 | `0x142335db0` | `FUN_142335db0` | - |
| 7 | `0x1423328c0` | `FUN_1423328c0` | - |
| 8 | `0x142336050` | `FUN_142336050` | - |

### Vftable `0x14312a878` · subobject +0x240 · 11 slots

COL `0x1432d8860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bab0` | `FUN_14232bab0` | - |
| 1 | `0x14233e880` | `FUN_14233e880` | - |
| 2 | `0x142330a10` | `FUN_142330a10` | - |
| 3 | `0x14234d3d0` | `FUN_14234d3d0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346ae0` | `FUN_142346ae0` | - |
| 6 | `0x1423406d0` | `FUN_1423406d0` | - |
| 7 | `0x14234c6d0` | `FUN_14234c6d0` | - |
| 8 | `0x142343200` | `FUN_142343200` | - |
| 9 | `0x142341020` | `FUN_142341020` | - |
| 10 | `0x142347130` | `FUN_142347130` | - |

## CryptoPP::DL_PublicKey_EC<class CryptoPP::ECP>

**class** · size unknown · bases `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>>`, `CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_Key<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a6e0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKey_EC<class CryptoPP::ECP>` · TD `0x143aa4710` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`ECP>>` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PublicKey<struct`<br>`CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312a6e0` · subobject +0x0 · 8 slots

COL `0x1432d8650` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339570` | `FUN_142339570` | - |
| 1 | `0x14232d590` | `FUN_14232d590` | - |
| 2 | `0x14233a9f0` | `FUN_14233a9f0` | - |
| 3 | `0x142348080` | `FUN_142348080` | - |
| 4 | `0x142337230` | `FUN_142337230` | - |
| 5 | `0x142333310` | `FUN_142333310` | - |
| 6 | `0x14233aab0` | `FUN_14233aab0` | - |
| 7 | `0x14232d780` | `FUN_14232d780` | - |

### Vftable `0x14312a728` · subobject +0x8 · 9 slots

COL `0x1432d8718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232babc` | `FUN_14232babc` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339650` | `FUN_142339650` | - |
| 5 | `0x142332270` | `FUN_142332270` | - |
| 6 | `0x142335dd0` | `FUN_142335dd0` | - |
| 7 | `0x142332980` | `FUN_142332980` | - |
| 8 | `0x1423360a0` | `FUN_1423360a0` | - |

### Vftable `0x14312a778` · subobject +0x218 · 11 slots

COL `0x1432d8740` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bac8` | `FUN_14232bac8` | - |
| 1 | `0x14233e8c0` | `FUN_14233e8c0` | - |
| 2 | `0x142330a30` | `FUN_142330a30` | - |
| 3 | `0x14234d490` | `FUN_14234d490` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346ad4` | `FUN_142346ad4` | - |
| 6 | `0x1423406c4` | `FUN_1423406c4` | - |
| 7 | `0x14234c6e0` | `FUN_14234c6e0` | - |
| 8 | `0x1423432c0` | `FUN_1423432c0` | - |
| 9 | `0x1423410b0` | `FUN_1423410b0` | - |
| 10 | `0x1423471c0` | `FUN_1423471c0` | - |

## CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_DSA>

**class** · size unknown · bases `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_DSA>`, `CryptoPP::DL_PublicKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_DSA, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143125818` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_DSA>` · TD `0x143aa39a0` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA>` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_DSA,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x143125818` · subobject +0x0 · 8 slots

COL `0x1432d66a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339580` | `FUN_142339580` | - |
| 1 | `0x14232d5a0` | `FUN_14232d5a0` | - |
| 2 | `0x14233aa40` | `FUN_14233aa40` | - |
| 3 | `0x1423480e0` | `FUN_1423480e0` | - |
| 4 | `0x1423372b0` | `FUN_1423372b0` | - |
| 5 | `0x1423333b0` | `FUN_1423333b0` | - |
| 6 | `0x14233aac0` | `FUN_14233aac0` | - |
| 7 | `0x14232d790` | `FUN_14232d790` | - |

### Vftable `0x143125860` · subobject +0x8 · 9 slots

COL `0x1432d6950` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bad4` | `FUN_14232bad4` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339670` | `FUN_142339670` | - |
| 5 | `0x142332290` | `FUN_142332290` | - |
| 6 | `0x142335df0` | `FUN_142335df0` | - |
| 7 | `0x142332a40` | `FUN_142332a40` | - |
| 8 | `0x1423360f0` | `FUN_1423360f0` | - |

### Vftable `0x1431258b0` · subobject +0x170 · 11 slots

COL `0x1432d6978` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232bae0` | `FUN_14232bae0` | - |
| 1 | `0x14233e900` | `FUN_14233e900` | - |
| 2 | `0x142330a50` | `FUN_142330a50` | - |
| 3 | `0x14234d550` | `FUN_14234d550` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346abc` | `FUN_142346abc` | - |
| 6 | `0x1423406ac` | `FUN_1423406ac` | - |
| 7 | `0x14234c6f0` | `FUN_14234c6f0` | - |
| 8 | `0x142343380` | `FUN_142343380` | - |
| 9 | `0x142341140` | `FUN_142341140` | - |
| 10 | `0x142347250` | `FUN_142347250` | - |

## CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>

**class** · size unknown · bases `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_GFP>`, `CryptoPP::DL_PublicKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_GFP, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312f3b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP>` · TD `0x143aa82a0` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP>` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_GFP,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312f3b0` · subobject +0x0 · 8 slots

COL `0x1432dc470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377d10` | `FUN_142377d10` | - |
| 1 | `0x142375160` | `FUN_142375160` | - |
| 2 | `0x14233aa40` | `FUN_14233aa40` | - |
| 3 | `0x1423480e0` | `FUN_1423480e0` | - |
| 4 | `0x1423372b0` | `FUN_1423372b0` | - |
| 5 | `0x1423333b0` | `FUN_1423333b0` | - |
| 6 | `0x1423780d0` | `FUN_1423780d0` | - |
| 7 | `0x142375250` | `FUN_142375250` | - |

### Vftable `0x14312f3f8` · subobject +0x8 · 9 slots

COL `0x1432dc680` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14237498c` | `FUN_14237498c` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377d80` | `FUN_142377d80` | - |
| 5 | `0x1423761d0` | `FUN_1423761d0` | - |
| 6 | `0x142376800` | `FUN_142376800` | - |
| 7 | `0x142376230` | `FUN_142376230` | - |
| 8 | `0x142376860` | `FUN_142376860` | - |

### Vftable `0x14312f448` · subobject +0x170 · 11 slots

COL `0x1432dc6a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374998` | `FUN_142374998` | - |
| 1 | `0x142378200` | `FUN_142378200` | - |
| 2 | `0x142375600` | `FUN_142375600` | - |
| 3 | `0x14237a8f0` | `FUN_14237a8f0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346abc` | `FUN_142346abc` | - |
| 6 | `0x1423406ac` | `FUN_1423406ac` | - |
| 7 | `0x142379b20` | `FUN_142379b20` | - |
| 8 | `0x142378a40` | `FUN_142378a40` | - |
| 9 | `0x142378510` | `FUN_142378510` | - |
| 10 | `0x142378f80` | `FUN_142378f80` | - |

## CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>

**class** · size unknown · bases `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>`, `CryptoPP::DL_PublicKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312fd28` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKey_GFP<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>` · TD `0x143aa8440` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKeyImpl<`<br>`class CryptoPP::`<br>`DL_GroupParameters_GF`<br>`P_DefaultSafePrime>` | 0 | -1 | 0 | 9 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey,`<br>`class CryptoPP::`<br>`DL_GroupParameters_GF`<br>`P_DefaultSafePrime,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 5 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 7 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 9 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 10 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312fd28` · subobject +0x0 · 8 slots

COL `0x1432dc968` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377d20` | `FUN_142377d20` | - |
| 1 | `0x142375170` | `FUN_142375170` | - |
| 2 | `0x14233aa40` | `FUN_14233aa40` | - |
| 3 | `0x1423480e0` | `FUN_1423480e0` | - |
| 4 | `0x1423372b0` | `FUN_1423372b0` | - |
| 5 | `0x1423333b0` | `FUN_1423333b0` | - |
| 6 | `0x1423780e0` | `FUN_1423780e0` | - |
| 7 | `0x142375260` | `FUN_142375260` | - |

### Vftable `0x14312fd70` · subobject +0x8 · 9 slots

COL `0x1432dcb80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423749a4` | `FUN_1423749a4` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377da0` | `FUN_142377da0` | - |
| 5 | `0x1423761f0` | `FUN_1423761f0` | - |
| 6 | `0x142376820` | `FUN_142376820` | - |
| 7 | `0x142376280` | `FUN_142376280` | - |
| 8 | `0x142376890` | `FUN_142376890` | - |

### Vftable `0x14312fdc0` · subobject +0x170 · 11 slots

COL `0x1432dcba8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1423749b0` | `FUN_1423749b0` | - |
| 1 | `0x142378240` | `GetVoidValueCx13Ecp` | - |
| 2 | `0x142375620` | `FUN_142375620` | - |
| 3 | `0x14237a9b0` | `FUN_14237a9b0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346abc` | `FUN_142346abc` | - |
| 6 | `0x1423406ac` | `FUN_1423406ac` | - |
| 7 | `0x142379b30` | `FUN_142379b30` | - |
| 8 | `0x142378b00` | `FUN_142378b00` | - |
| 9 | `0x1423785a0` | `FUN_1423785a0` | - |
| 10 | `0x142379010` | `FUN_142379010` | - |

## CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_DSA>

**class** · size unknown · bases `CryptoPP::DL_PublicKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_DSA, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x143125720` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_DSA>` · TD `0x143aa1840` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey, class`<br>`CryptoPP::`<br>`DL_GroupParameters_DSA,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 8 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 9 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x143125720` · subobject +0x0 · 8 slots

COL `0x1432d6ee0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339580` | `FUN_142339580` | - |
| 1 | `0x14232d5a0` | `FUN_14232d5a0` | - |
| 2 | `0x14233aa40` | `FUN_14233aa40` | - |
| 3 | `0x1423480e0` | `FUN_1423480e0` | - |
| 4 | `0x1423372b0` | `FUN_1423372b0` | - |
| 5 | `0x1423333b0` | `FUN_1423333b0` | - |
| 6 | `0x14233aac0` | `FUN_14233aac0` | - |
| 7 | `0x14232d790` | `FUN_14232d790` | - |

### Vftable `0x143125768` · subobject +0x8 · 9 slots

COL `0x1432d6f08` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba8c` | `FUN_14232ba8c` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339670` | `FUN_142339670` | - |
| 5 | `0x142332290` | `FUN_142332290` | - |
| 6 | `0x142335df0` | `FUN_142335df0` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x1431257b8` · subobject +0x170 · 11 slots

COL `0x1432d6f30` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba98` | `FUN_14232ba98` | - |
| 1 | `0x14233e900` | `FUN_14233e900` | - |
| 2 | `0x142330a50` | `FUN_142330a50` | - |
| 3 | `0x14234d550` | `FUN_14234d550` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346abc` | `FUN_142346abc` | - |
| 6 | `0x1423406ac` | `FUN_1423406ac` | - |
| 7 | `0x14234c6f0` | `FUN_14234c6f0` | - |
| 8 | `0x142343380` | `FUN_142343380` | - |
| 9 | `0x142341140` | `FUN_142341140` | - |
| 10 | `0x142347250` | `FUN_142347250` | - |

## CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>>

**class** · size unknown · bases `CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_Key<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a5e8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::EC2N>>` · TD `0x143aa1970` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKey<struct`<br>`CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey, class`<br>`CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 8 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 9 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312a5e8` · subobject +0x0 · 8 slots

COL `0x1432d83a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339560` | `FUN_142339560` | - |
| 1 | `0x14232d580` | `FUN_14232d580` | - |
| 2 | `0x14233a9a0` | `FUN_14233a9a0` | - |
| 3 | `0x142348020` | `FUN_142348020` | - |
| 4 | `0x1423371b0` | `FUN_1423371b0` | - |
| 5 | `0x142333270` | `FUN_142333270` | - |
| 6 | `0x14233aaa0` | `FUN_14233aaa0` | - |
| 7 | `0x14232d770` | `FUN_14232d770` | - |

### Vftable `0x14312a630` · subobject +0x8 · 9 slots

COL `0x1432d85b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba5c` | `FUN_14232ba5c` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339630` | `FUN_142339630` | - |
| 5 | `0x142332250` | `FUN_142332250` | - |
| 6 | `0x142335db0` | `FUN_142335db0` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x14312a680` · subobject +0x240 · 11 slots

COL `0x1432d85d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba68` | `FUN_14232ba68` | - |
| 1 | `0x14233e880` | `FUN_14233e880` | - |
| 2 | `0x142330a10` | `FUN_142330a10` | - |
| 3 | `0x14234d3d0` | `FUN_14234d3d0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346ae0` | `FUN_142346ae0` | - |
| 6 | `0x1423406d0` | `FUN_1423406d0` | - |
| 7 | `0x14234c6d0` | `FUN_14234c6d0` | - |
| 8 | `0x142343200` | `FUN_142343200` | - |
| 9 | `0x142341020` | `FUN_142341020` | - |
| 10 | `0x142347130` | `FUN_142347130` | - |

## CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>>

**class** · size unknown · bases `CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_Key<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312a440` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_EC<class CryptoPP::ECP>>` · TD `0x143aa1900` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKey<struct`<br>`CryptoPP::ECPPoint>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey, class`<br>`CryptoPP::`<br>`DL_GroupParameters_EC<`<br>`class CryptoPP::`<br>`ECP>, class CryptoPP:`<br>`:OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 8 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 9 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312a440` · subobject +0x0 · 8 slots

COL `0x1432d80f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142339570` | `FUN_142339570` | - |
| 1 | `0x14232d590` | `FUN_14232d590` | - |
| 2 | `0x14233a9f0` | `FUN_14233a9f0` | - |
| 3 | `0x142348080` | `FUN_142348080` | - |
| 4 | `0x142337230` | `FUN_142337230` | - |
| 5 | `0x142333310` | `FUN_142333310` | - |
| 6 | `0x14233aab0` | `FUN_14233aab0` | - |
| 7 | `0x14232d780` | `FUN_14232d780` | - |

### Vftable `0x14312a488` · subobject +0x8 · 9 slots

COL `0x1432d8300` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba74` | `FUN_14232ba74` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142339650` | `FUN_142339650` | - |
| 5 | `0x142332270` | `FUN_142332270` | - |
| 6 | `0x142335dd0` | `FUN_142335dd0` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x14312a4d8` · subobject +0x218 · 11 slots

COL `0x1432d8328` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232ba80` | `FUN_14232ba80` | - |
| 1 | `0x14233e8c0` | `FUN_14233e8c0` | - |
| 2 | `0x142330a30` | `FUN_142330a30` | - |
| 3 | `0x14234d490` | `FUN_14234d490` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346ad4` | `FUN_142346ad4` | - |
| 6 | `0x1423406c4` | `FUN_1423406c4` | - |
| 7 | `0x14234c6e0` | `FUN_14234c6e0` | - |
| 8 | `0x1423432c0` | `FUN_1423432c0` | - |
| 9 | `0x1423410b0` | `FUN_1423410b0` | - |
| 10 | `0x1423471c0` | `FUN_1423471c0` | - |

## CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_GFP>

**class** · size unknown · bases `CryptoPP::DL_PublicKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_GFP, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312f2b8` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_GFP>` · TD `0x143aa7d60` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey, class`<br>`CryptoPP::`<br>`DL_GroupParameters_GFP,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 8 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 9 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312f2b8` · subobject +0x0 · 8 slots

COL `0x1432dd7d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377d10` | `FUN_142377d10` | - |
| 1 | `0x142375160` | `FUN_142375160` | - |
| 2 | `0x14233aa40` | `FUN_14233aa40` | - |
| 3 | `0x1423480e0` | `FUN_1423480e0` | - |
| 4 | `0x1423372b0` | `FUN_1423372b0` | - |
| 5 | `0x1423333b0` | `FUN_1423333b0` | - |
| 6 | `0x1423780d0` | `FUN_1423780d0` | - |
| 7 | `0x142375250` | `FUN_142375250` | - |

### Vftable `0x14312f300` · subobject +0x8 · 9 slots

COL `0x1432dd800` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14237495c` | `FUN_14237495c` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377d80` | `FUN_142377d80` | - |
| 5 | `0x1423761d0` | `FUN_1423761d0` | - |
| 6 | `0x142376800` | `FUN_142376800` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x14312f350` · subobject +0x170 · 11 slots

COL `0x1432dd828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374968` | `FUN_142374968` | - |
| 1 | `0x142378200` | `FUN_142378200` | - |
| 2 | `0x142375600` | `FUN_142375600` | - |
| 3 | `0x14237a8f0` | `FUN_14237a8f0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346abc` | `FUN_142346abc` | - |
| 6 | `0x1423406ac` | `FUN_1423406ac` | - |
| 7 | `0x142379b20` | `FUN_142379b20` | - |
| 8 | `0x142378a40` | `FUN_142378a40` | - |
| 9 | `0x142378510` | `FUN_142378510` | - |
| 10 | `0x142378f80` | `FUN_142378f80` | - |

## CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>

**class** · size unknown · bases `CryptoPP::DL_PublicKey<class CryptoPP::Integer>`, `CryptoPP::DL_Key<class CryptoPP::Integer>`, `CryptoPP::DL_KeyImpl<class CryptoPP::X509PublicKey, class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime, class CryptoPP::OID>`, `CryptoPP::X509PublicKey`, `CryptoPP::ASN1CryptoMaterial<class CryptoPP::PublicKey>`, `CryptoPP::ASN1Object`, `CryptoPP::PublicKey`, `CryptoPP::CryptoMaterial`, `CryptoPP::NameValuePairs` (RTTI) · namespace `CryptoPP` · vftable `0x14312fc30` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_PublicKeyImpl<class CryptoPP::DL_GroupParameters_GFP_DefaultSafePrime>` · TD `0x143aa7e20` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_PublicKey<class`<br>`CryptoPP::Integer>` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::DL_Key<`<br>`class CryptoPP::`<br>`Integer>` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `CryptoPP::`<br>`DL_KeyImpl<class`<br>`CryptoPP::`<br>`X509PublicKey, class`<br>`CryptoPP::`<br>`DL_GroupParameters_GFP`<br>`_DefaultSafePrime,`<br>`class CryptoPP::`<br>`OID>` | 8 | -1 | 0 | 6 | 64 | - |
| 4 | `CryptoPP::`<br>`X509PublicKey` | 8 | -1 | 0 | 5 | 64 | - |
| 5 | `CryptoPP::`<br>`ASN1CryptoMaterial<`<br>`class CryptoPP::`<br>`PublicKey>` | 8 | -1 | 0 | 4 | 64 | - |
| 6 | `CryptoPP::`<br>`ASN1Object` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `CryptoPP::PublicKey` | 16 | -1 | 0 | 2 | 64 | - |
| 8 | `CryptoPP::`<br>`CryptoMaterial` | 0 | 16 | 4 | 1 | 80 | - |
| 9 | `CryptoPP::`<br>`NameValuePairs` | 0 | 16 | 4 | 0 | 64 | - |

### Vftable `0x14312fc30` · subobject +0x0 · 8 slots

COL `0x1432de9c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142377d20` | `FUN_142377d20` | - |
| 1 | `0x142375170` | `FUN_142375170` | - |
| 2 | `0x14233aa40` | `FUN_14233aa40` | - |
| 3 | `0x1423480e0` | `FUN_1423480e0` | - |
| 4 | `0x1423372b0` | `FUN_1423372b0` | - |
| 5 | `0x1423333b0` | `FUN_1423333b0` | - |
| 6 | `0x1423780e0` | `FUN_1423780e0` | - |
| 7 | `0x142375260` | `FUN_142375260` | - |

### Vftable `0x14312fc78` · subobject +0x8 · 9 slots

COL `0x1432de9f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374974` | `FUN_142374974` | - |
| 1 | `0x14236def0` | `FUN_14236def0` | - |
| 2 | `0x14236ef80` | `FUN_14236ef80` | - |
| 3 | `0x142332a90` | `FUN_142332a90` | - |
| 4 | `0x142377da0` | `FUN_142377da0` | - |
| 5 | `0x1423761f0` | `FUN_1423761f0` | - |
| 6 | `0x142376820` | `FUN_142376820` | - |
| 7 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 8 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

### Vftable `0x14312fcc8` · subobject +0x170 · 11 slots

COL `0x1432dea18` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142374980` | `FUN_142374980` | - |
| 1 | `0x142378240` | `GetVoidValueCx13Ecp` | - |
| 2 | `0x142375620` | `FUN_142375620` | - |
| 3 | `0x14237a9b0` | `FUN_14237a9b0` | - |
| 4 | `0x14234c710` | `FUN_14234c710` | - |
| 5 | `0x142346abc` | `FUN_142346abc` | - |
| 6 | `0x1423406ac` | `FUN_1423406ac` | - |
| 7 | `0x142379b30` | `FUN_142379b30` | - |
| 8 | `0x142378b00` | `FUN_142378b00` | - |
| 9 | `0x1423785a0` | `FUN_1423785a0` | - |
| 10 | `0x142379010` | `FUN_142379010` | - |

## CryptoPP::DL_SignatureMessageEncodingMethod_DSA

**class** · size unknown · bases `CryptoPP::PK_DeterministicSignatureMessageEncodingMethod`, `CryptoPP::PK_SignatureMessageEncodingMethod` (RTTI) · namespace `CryptoPP` · vftable `0x143124e40` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignatureMessageEncodingMethod_DSA` · TD `0x143aa32c0` · 1 RTTI vftables, 10 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PK_DeterministicSignat`<br>`ureMessageEncodingMeth`<br>`od` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::`<br>`PK_SignatureMessageEncodingMethod` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x143124e40` · subobject +0x0 · 10 slots

COL `0x1432d57b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d0d0` | `FUN_14232d0d0` | - |
| 1 | `0x142341640` | `FUN_142341640` | - |
| 2 | `0x142341580` | `FUN_142341580` | - |
| 3 | `0x142345c90` | `FUN_142345c90` | - |
| 4 | `0x142344f10` | `FUN_142344f10` | - |
| 5 | `0x142344f00` | `FUN_142344f00` | - |
| 6 | `0x1423764f0` | `FUN_1423764f0` | - |
| 7 | `0x142371cf0` | `FUN_142371cf0` | - |
| 8 | `0x1423459f0` | `FUN_1423459f0` | - |
| 9 | `0x142345a50` | `FUN_142345a50` | - |

## CryptoPP::DL_SignatureMessageEncodingMethod_NR

**class** · size unknown · bases `CryptoPP::PK_DeterministicSignatureMessageEncodingMethod`, `CryptoPP::PK_SignatureMessageEncodingMethod` (RTTI) · namespace `CryptoPP` · vftable `0x14312f1b0` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignatureMessageEncodingMethod_NR` · TD `0x143aa8180` · 1 RTTI vftables, 10 slots · flags: rtti-only, nested-class, sdk

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`PK_DeterministicSignat`<br>`ureMessageEncodingMeth`<br>`od` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CryptoPP::`<br>`PK_SignatureMessageEncodingMethod` | 0 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312f1b0` · subobject +0x0 · 10 slots

COL `0x1432dc2a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x142375110` | `FUN_142375110` | - |
| 1 | `0x142341640` | `FUN_142341640` | - |
| 2 | `0x142341580` | `FUN_142341580` | - |
| 3 | `0x142345c90` | `FUN_142345c90` | - |
| 4 | `0x142344f10` | `FUN_142344f10` | - |
| 5 | `0x142344f00` | `FUN_142344f00` | - |
| 6 | `0x1423765f0` | `FUN_1423765f0` | - |
| 7 | `0x142371cf0` | `FUN_142371cf0` | - |
| 8 | `0x1423459f0` | `FUN_1423459f0` | - |
| 9 | `0x142345a50` | `FUN_142345a50` | - |

## CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<class CryptoPP::Integer>>` · TD `0x143aa70d0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>>` · TD `0x143aa53e0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>>` · TD `0x143aa6390` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<class CryptoPP::Integer>>` · TD `0x143aa7610` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<struct CryptoPP::EC2NPoint>>` · TD `0x143aa5b30` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Verifier, class CryptoPP::DL_PublicKey<struct CryptoPP::ECPPoint>>` · TD `0x143aa6ad0` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SignerBase<class CryptoPP::Integer>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignerBase<class CryptoPP::Integer>` · TD `0x143aa7080` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>` · TD `0x143aa5390` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>

**class** · size unknown · namespace `CryptoPP` · vftable unknown · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>` · TD `0x143aa6340` · flags: rtti-only, template-instantiation, nested-class, sdk, no-vftable

*No vftable and no source view: this type is known only from the exe RTTI.*

## CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>>

**class** · size 0x258 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>, struct CryptoPP::ECDSA<class CryptoPP::EC2N, class CryptoPP::SHA256>>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::EC2N>, struct CryptoPP::ECDSA<class CryptoPP::EC2N, class CryptoPP::SHA256>>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>`, `CryptoPP::DL_SignerBase<struct CryptoPP::EC2NPoint>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>>`, `CryptoPP::PK_Signer`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PrivateKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<struct CryptoPP::EC2NPoint>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b150` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::EC2N>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>>` · TD `0x143aa4cb0` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`struct CryptoPP::`<br>`EC2NPoint>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>,`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_WithSig`<br>`naturePairwiseConsist`<br>`encyTest<class`<br>`CryptoPP::`<br>`DL_PrivateKey_EC<`<br>`class CryptoPP::`<br>`EC2N>, struct`<br>`CryptoPP::ECDSA<`<br>`class CryptoPP::`<br>`EC2N, class CryptoPP:`<br>`:SHA256>>>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`struct CryptoPP::`<br>`EC2NPoint>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>,`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_WithSig`<br>`naturePairwiseConsist`<br>`encyTest<class`<br>`CryptoPP::`<br>`DL_PrivateKey_EC<`<br>`class CryptoPP::`<br>`EC2N>, struct`<br>`CryptoPP::ECDSA<`<br>`class CryptoPP::`<br>`EC2N, class CryptoPP:`<br>`:SHA256>>>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`struct CryptoPP::`<br>`EC2NPoint>, class`<br>`CryptoPP::DL_SS<`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`EC2N>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_SignerBase<`<br>`struct CryptoPP::`<br>`EC2NPoint>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Signer, class`<br>`CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`EC2NPoint>>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Signer` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`EC2NPoint>>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b150` · subobject +0x0 · 19 slots

COL `0x1432d9638` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cae0` | `FUN_14232cae0` | - |
| 1 | `0x142349440` | `FUN_142349440` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x1423412e0` | `FUN_1423412e0` | - |
| 4 | `0x142341590` | `FUN_142341590` | - |
| 5 | `0x1423403b0` | `FUN_1423403b0` | - |
| 6 | `0x14232f130` | `FUN_14232f130` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345bd0` | `FUN_142345bd0` | - |
| 9 | `0x1423427c0` | `FUN_1423427c0` | - |
| 10 | `0x14233fc90` | `FUN_14233fc90` | - |
| 11 | `0x142307740` | `FUN_142307740` | - |
| 12 | `0x142348770` | `FUN_142348770` | - |
| 13 | `0x142307790` | `FUN_142307790` | - |
| 14 | `0x142307820` | `FUN_142307820` | - |
| 15 | `0x14233cbe0` | `FUN_14233cbe0` | - |
| 16 | `0x14233a4b0` | `FUN_14233a4b0` | - |
| 17 | `0x14233a260` | `FUN_14233a260` | - |
| 18 | `0x142339db0` | `FUN_142339db0` | - |

### Vftable `0x14312b1f0` · subobject +0x8 · 7 slots

COL `0x1432d9aa0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232baec` | `FUN_14232baec` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232dda0` | `FUN_14232dda0` | - |
| 3 | `0x14232d6d0` | `FUN_14232d6d0` | - |
| 4 | `0x14233a350` | `FUN_14233a350` | - |
| 5 | `0x14232d710` | `FUN_14232d710` | - |
| 6 | `0x14233a990` | `FUN_14233a990` | - |

### Vftable `0x14312b230` · subobject +0x10 · 2 slots

COL `0x1432d9ac8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d650` | `FUN_14232d650` | - |
| 1 | `0x14233a2d0` | `FUN_14233a2d0` | - |

## CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>>

**class** · size 0x210 (scan) · bases `CryptoPP::DL_ObjectImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>, struct CryptoPP::ECDSA<class CryptoPP::ECP, class CryptoPP::SHA256>>>`, `CryptoPP::DL_ObjectImplBase<class CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>, struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>, class CryptoPP::DL_PrivateKey_WithSignaturePairwiseConsistencyTest<class CryptoPP::DL_PrivateKey_EC<class CryptoPP::ECP>, struct CryptoPP::ECDSA<class CryptoPP::ECP, class CryptoPP::SHA256>>>`, `CryptoPP::AlgorithmImpl<class CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>, class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>>`, `CryptoPP::DL_SignerBase<struct CryptoPP::ECPPoint>`, `CryptoPP::DL_SignatureSchemeBase<class CryptoPP::PK_Signer, class CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>>`, `CryptoPP::PK_Signer`, `CryptoPP::PK_SignatureScheme`, `CryptoPP::PrivateKeyAlgorithm`, `CryptoPP::AsymmetricAlgorithm`, `CryptoPP::Algorithm`, `CryptoPP::Clonable`, `CryptoPP::DL_Base<class CryptoPP::DL_PrivateKey<struct CryptoPP::ECPPoint>>` (RTTI) · namespace `CryptoPP` · vftable `0x14312b380` · source - (RTTI only) · status rtti-only

RTTI `CryptoPP::DL_SignerImpl<struct CryptoPP::DL_SignatureSchemeOptions<class CryptoPP::DL_SS<struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256, int>, struct CryptoPP::DL_Keys_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_Algorithm_ECDSA<class CryptoPP::ECP>, class CryptoPP::DL_SignatureMessageEncodingMethod_DSA, class CryptoPP::SHA256>>` · TD `0x143aa5c60` · 3 RTTI vftables, 28 slots · flags: rtti-only, template-instantiation, nested-class, sdk, size-scan

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CryptoPP::`<br>`DL_ObjectImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`struct CryptoPP::`<br>`ECPPoint>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>,`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_WithSig`<br>`naturePairwiseConsist`<br>`encyTest<class`<br>`CryptoPP::`<br>`DL_PrivateKey_EC<`<br>`class CryptoPP::`<br>`ECP>, struct`<br>`CryptoPP::ECDSA<`<br>`class CryptoPP::`<br>`ECP, class CryptoPP:`<br>`:SHA256>>>` | 0 | -1 | 0 | 11 | 64 | - |
| 2 | `CryptoPP::`<br>`DL_ObjectImplBase<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`struct CryptoPP::`<br>`ECPPoint>, struct`<br>`CryptoPP::`<br>`DL_SignatureSchemeOptions<`<br>`class CryptoPP::`<br>`DL_SS<struct`<br>`CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>,`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256>, class`<br>`CryptoPP::`<br>`DL_PrivateKey_WithSig`<br>`naturePairwiseConsist`<br>`encyTest<class`<br>`CryptoPP::`<br>`DL_PrivateKey_EC<`<br>`class CryptoPP::`<br>`ECP>, struct`<br>`CryptoPP::ECDSA<`<br>`class CryptoPP::`<br>`ECP, class CryptoPP:`<br>`:SHA256>>>` | 0 | -1 | 0 | 10 | 64 | - |
| 3 | `CryptoPP::`<br>`AlgorithmImpl<`<br>`class CryptoPP::`<br>`DL_SignerBase<`<br>`struct CryptoPP::`<br>`ECPPoint>, class`<br>`CryptoPP::DL_SS<`<br>`struct CryptoPP::`<br>`DL_Keys_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_Algorithm_ECDSA<`<br>`class CryptoPP::`<br>`ECP>, class`<br>`CryptoPP::`<br>`DL_SignatureMessageEn`<br>`codingMethod_DSA,`<br>`class CryptoPP::`<br>`SHA256, int>>` | 0 | -1 | 0 | 9 | 64 | - |
| 4 | `CryptoPP::`<br>`DL_SignerBase<`<br>`struct CryptoPP::`<br>`ECPPoint>` | 0 | -1 | 0 | 8 | 64 | - |
| 5 | `CryptoPP::`<br>`DL_SignatureSchemeBase<`<br>`class CryptoPP::`<br>`PK_Signer, class`<br>`CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`ECPPoint>>` | 0 | -1 | 0 | 7 | 64 | - |
| 6 | `CryptoPP::`<br>`PK_Signer` | 0 | -1 | 0 | 5 | 64 | - |
| 7 | `CryptoPP::`<br>`PK_SignatureScheme` | 0 | -1 | 0 | 0 | 64 | - |
| 8 | `CryptoPP::`<br>`PrivateKeyAlgorithm` | 8 | -1 | 0 | 3 | 64 | - |
| 9 | `CryptoPP::`<br>`AsymmetricAlgorithm` | 8 | -1 | 0 | 2 | 64 | - |
| 10 | `CryptoPP::`<br>`Algorithm` | 8 | -1 | 0 | 1 | 64 | - |
| 11 | `CryptoPP::Clonable` | 8 | -1 | 0 | 0 | 64 | - |
| 12 | `CryptoPP::DL_Base<`<br>`class CryptoPP::`<br>`DL_PrivateKey<`<br>`struct CryptoPP::`<br>`ECPPoint>>` | 16 | -1 | 0 | 0 | 64 | - |

### Vftable `0x14312b380` · subobject +0x0 · 19 slots

COL `0x1432da028` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232cb60` | `FUN_14232cb60` | - |
| 1 | `0x1423494d0` | `FUN_1423494d0` | - |
| 2 | `0x142341600` | `FUN_142341600` | - |
| 3 | `0x142341350` | `FUN_142341350` | - |
| 4 | `0x1423415a0` | `FUN_1423415a0` | - |
| 5 | `0x1423403c0` | `FUN_1423403c0` | - |
| 6 | `0x14232f150` | `FUN_14232f150` | - |
| 7 | `0x1423497d0` | `FUN_1423497d0` | - |
| 8 | `0x142345bf0` | `FUN_142345bf0` | - |
| 9 | `0x142342820` | `FUN_142342820` | - |
| 10 | `0x14233fd40` | `FUN_14233fd40` | - |
| 11 | `0x142307740` | `FUN_142307740` | - |
| 12 | `0x142348bc0` | `FUN_142348bc0` | - |
| 13 | `0x142307790` | `FUN_142307790` | - |
| 14 | `0x142307820` | `FUN_142307820` | - |
| 15 | `0x14233cbf0` | `FUN_14233cbf0` | - |
| 16 | `0x14233a4c0` | `FUN_14233a4c0` | - |
| 17 | `0x14233a270` | `FUN_14233a270` | - |
| 18 | `0x142339dc0` | `FUN_142339dc0` | - |

### Vftable `0x14312b420` · subobject +0x8 · 7 slots

COL `0x1432da490` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232baf8` | `FUN_14232baf8` | - |
| 1 | `0x1403904d0` | `CryptoPP::Clonable::Clone` | - |
| 2 | `0x14232ddc0` | `FUN_14232ddc0` | - |
| 3 | `0x14232d6d0` | `FUN_14232d6d0` | - |
| 4 | `0x14233a350` | `FUN_14233a350` | - |
| 5 | `0x14232d720` | `FUN_14232d720` | - |
| 6 | `0x14233a990` | `FUN_14233a990` | - |

### Vftable `0x14312b460` · subobject +0x10 · 2 slots

COL `0x1432da4b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14232d660` | `FUN_14232d660` | - |
| 1 | `0x14233a2e0` | `FUN_14233a2e0` | - |

---
[Class Atlas](Class-Atlas) · [Class Atlas - sdk](Class-Atlas---sdk)

