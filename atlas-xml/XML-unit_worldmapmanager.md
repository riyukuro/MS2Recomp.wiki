# XML unit worldmapmanager

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/guess/worldmapmanager.cpp` |
| Loader | no single loader; readers: `LoadWorldMapFiles` (0x141b95640) |
| Category | guess |
| Attributes | 12 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `map`

## Element `map`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `code` | `unsigned` | `nCode` | `(empty)` |  | `LoadWorldMapFiles`<br>0x141b95640 | 419 |
| `code` | `int` | `m_34` | `(empty)` |  | `LoadWorldMapFiles`<br>0x141b95640 | 431 |
| `x` | `int` | `m_24` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 436 |
| `y` | `int` | `m_28` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 437 |
| `z` | `int` | `m_2c` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 438 |
| `size` | `int` | `m_30` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 439 |
| `type` | `int` | `m_20` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 440 |
| `public` | `bool` | `m_21` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 441 |
| `default` | `bool` | `bDefault` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 442 |
| `dungeon` | `unsigned` | `m_70` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 444 |
| `quest` | `unsigned` | `m_74` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 445 |
| `customContinent` | `int` | `m_78` |  |  | `LoadWorldMapFiles`<br>0x141b95640 | 446 |
