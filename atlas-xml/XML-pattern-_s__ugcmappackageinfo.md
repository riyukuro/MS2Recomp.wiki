# XML file pattern `./Data/Xml/ExportedUGCMap/%s.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `./Data/Xml/ExportedUGCMap/%s.xml` |
| Source unit | `src/ms2/commonfiles/ugcmappackageinfo.cpp` |
| Loader | `LoadExportedUGCMap` (0x1408b9cb0) in `src/ms2/commonfiles/`<br>`ugcmappackageinfo.cpp` |
| Category | common |
| Attributes | 6 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ugcmap`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `itemID` | `int` | `m_nItemId` |  |  | `FUN_1408b98f0`<br>0x1408b98f0 | 97 |
| `itemCount` | `int` | `m_nItemCount` |  |  | `FUN_1408b98f0`<br>0x1408b98f0 | 98 |
| `offsetCubePoint3` | `CString` | `strPoint` |  |  | `FUN_1408b98f0`<br>0x1408b98f0 | 100 |
| `rotation` | `float` | `m_fRotation` |  |  | `FUN_1408b98f0`<br>0x1408b98f0 | 104 |
| `isNotPlace` | `bool` | `m_bNotPlace` |  |  | `FUN_1408b98f0`<br>0x1408b98f0 | 106 |

## Element `ugcmap`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `indoorSizeType` | `CString` | `m_strIndoorSizeType` |  |  | `LoadExportedUGCMap`<br>0x1408b9cb0 | 176 |
