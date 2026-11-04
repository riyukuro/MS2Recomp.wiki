# XML unit nifeffectparam

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/nifeffectparam.cpp` |
| Loader | no single loader; readers: `vfunc_1` (0x141548b90) |
| Category | client |
| Attributes | 28 (4 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `applyNodeTransform`
- `attachInfo`
- `lerp`
- `transform`
- `update`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `filePath` | `CString` | `m_strFilePath` |  |  | `vfunc_1`<br>0x141548b90 | 367 |
| `effectObjectKfmName` | `CString` | `m_strEffectObjectKfm` |  |  | `vfunc_1`<br>0x141548b90 | 373 |
| `notForceStop` | `bool` | `m_bNotForceStop` |  |  | `vfunc_1`<br>0x141548b90 | 374 |
| `bipedLoop` | `bool` | `m_bBipedLoop` |  |  | `vfunc_1`<br>0x141548b90 | 375 |
| `viewDistance` | `float` | `m_fViewDistance` |  |  | `vfunc_1`<br>0x141548b90 | 376 |
| `offFadeOut` | `bool` | `m_bOffFadeOut` |  |  | `vfunc_1`<br>0x141548b90 | 377 |
| `myReferCount` | `int` | `m_nMyReferCount` |  |  | `vfunc_1`<br>0x141548b90 | 378 |
| `otherReferCount` | `int` | `m_nOtherReferCount` |  |  | `vfunc_1`<br>0x141548b90 | 379 |

## Element `applyNodeTransform`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `translate` | `bool` | `bApplyTranslate` |  |  | `vfunc_1`<br>0x141548b90 | 411 |
| `rotation` | `?` | `bApplyRotation` |  |  | `vfunc_1`<br>0x141548b90 | 412 |
| `scale` | `?` | `bApplyScale` |  |  | `vfunc_1`<br>0x141548b90 | 413 |

## Element `attachInfo`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `applyNodeTransform` | `bool` | `m_bApplyNodeTransform` |  |  | `vfunc_1`<br>0x141548b90 | 391 |
| `parentNode` | `CString` | `m_strParentNode` |  |  | `vfunc_1`<br>0x141548b90 | 392 |
| `onGround` | `int` | `m_bOnGround` |  |  | `vfunc_1`<br>0x141548b90 | 393 |
| `useLighting` | `bool` | `m_bUseLighting` |  |  | `vfunc_1`<br>0x141548b90 | 394 |
| `useShadow` | `bool` | `m_bUseShadow` |  |  | `vfunc_1`<br>0x141548b90 | 395 |
| `attachToNode` | `bool` | `bAttachToNode` |  |  | `vfunc_1`<br>0x141548b90 | 397 |

## Element `lerp`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `type` | `CString` | `m_strLerpType` |  |  | `vfunc_1`<br>0x141548b90 | 418 |
| `MaxLength` | `float` | `m_fMaxLength` |  |  | `vfunc_1`<br>0x141548b90 | 419 |
| `MinLength` | `float` | `m_fMinLength` |  |  | `vfunc_1`<br>0x141548b90 | 420 |
| `Step` | `float` | `m_fStep` |  |  | `vfunc_1`<br>0x141548b90 | 421 |
| `Velocity` | `float` | `m_fVelocity` |  |  | `vfunc_1`<br>0x141548b90 | 422 |

## Element `transform`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `translate` | `Vector3` | `m_ptTranslate` |  |  | `vfunc_1`<br>0x141548b90 | 383 |
| `rotation` | `Vector3` | `m_ptRotation` |  |  | `vfunc_1`<br>0x141548b90 | 384 |
| `scale` | `float` | `m_fScale` |  |  | `vfunc_1`<br>0x141548b90 | 385 |

## Element `update`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `translate` | `bool` | `bUpdateTranslate` |  |  | `vfunc_1`<br>0x141548b90 | 404 |
| `rotation` | `?` | `bUpdateRotation` |  |  | `vfunc_1`<br>0x141548b90 | 405 |
| `scale` | `?` | `bUpdateScale` |  |  | `vfunc_1`<br>0x141548b90 | 406 |

> 4 attribute(s) on this page have an unresolved C++ type (`?`). They are still listed with their XML name and output field.
