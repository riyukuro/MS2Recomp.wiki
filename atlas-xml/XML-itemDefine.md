# XML table `itemDefine.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `itemDefine.xml` |
| Source unit | `src/ms2/commonfiles/banktable.cpp` |
| Loader | `LoadItemDefine` (0x1401b4460) in `src/ms2/commonfiles/`<br>`banktable.cpp` |
| Category | common |
| Attributes | 3 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > key`

## Element `ms2 > key`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `m_nId` |  |  | `LoadItemDefine`<br>0x1401b4460 | 249 |
| `type` | `int` | `m_nType` |  |  | `LoadItemDefine`<br>0x1401b4460 | 251 |
| `subType` | `int` | `m_nSubType` |  |  | `LoadItemDefine`<br>0x1401b4460 | 252 |
