# XML table `fishHabitat.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `fishHabitat.xml` |
| Source unit | `src/ms2/commonfiles/fishsimultedata.cpp` |
| Loader | `LoadHabitats` (0x1403b2a80) in `src/ms2/commonfiles/`<br>`fishsimultedata.cpp` |
| Category | common |
| Attributes | 2 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `ms2 > fish`

## Element `ms2 > fish`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `unsigned` | `nId` |  |  | `LoadHabitats`<br>0x1403b2a80 | 426 |
| `habitat` | `CStringW` | `strHabitat` |  |  | `LoadHabitats`<br>0x1403b2a80 | 427 |
