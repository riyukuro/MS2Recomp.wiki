# XML table `TriggerVoice.xml`

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `TriggerVoice.xml` |
| Source unit | `src/ms2/client/ms2/soundproperty.cpp` |
| Loader | `Load` (0x141791940) in `src/ms2/client/ms2/soundproperty.cpp` |
| Category | client |
| Attributes | 16 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `eventSound`
- `hitSound`
- `pitchSound`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `soundID` | `Unk_FcStrList` | `m_sounds` |  |  | `Load`<br>0x141790ae0 | 259 |
| `group` | `CString` | `m_strGroup` |  |  | `Load`<br>0x141790ae0 | 260 |
| `byGender` | `bool` | `m_bByGender` |  |  | `Load`<br>0x141790ae0 | 261 |
| `byJob` | `bool` | `m_bByJob` |  |  | `Load`<br>0x141790ae0 | 262 |
| `cooltimeID` | `unsigned`<br>`int` | `m_nCooltimeId` |  |  | `Load`<br>0x141790ae0 | 263 |
| `jobSoundID` | `CString` | `strJobs` |  |  | `Load`<br>0x141790ae0 | 267 |
| `byGender` | `int` | `m_bByGender` |  |  | `Load`<br>0x1417911e0 | 350 |
| `byJob` | `int` | `m_bByJob` |  |  | `Load`<br>0x1417911e0 | 351 |

## Element `eventSound`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `job` | `int` | `nJob` |  |  | `LoadEventSound`<br>0x141792740 | 601 |
| `gender` | `int` | `nGender` |  |  | `LoadEventSound`<br>0x141792740 | 602 |

## Element `hitSound`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `AttackMaterial` | `int` | `nAttack` |  |  | `LoadHitSound`<br>0x141792180 | 512 |
| `DefenceMeterial` | `int` | `nDefence` |  |  | `LoadHitSound`<br>0x141792180 | 513 |
| `soundID` | `int` | `nSoundId` |  |  | `LoadHitSound`<br>0x141792180 | 514 |

## Element `pitchSound`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `id` | `int` | `nId` |  |  | `LoadPitchSound`<br>0x141792570 | 560 |
| `pitchUnit` | `int` | `nUnit` |  |  | `LoadPitchSound`<br>0x141792570 | 561 |
| `pitch` | `float` | `fPitch` |  |  | `LoadPitchSound`<br>0x141792570 | 562 |
