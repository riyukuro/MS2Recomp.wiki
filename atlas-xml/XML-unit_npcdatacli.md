# XML unit npcdatacli

Back to [XML Tables Index](XML-Tables-Index).

| | |
|---|---|
| Data file | `(path passed in)` |
| Source unit | `src/ms2/client/ms2/npcdatacli.cpp` |
| Loader | no single loader; readers: `LoadXml` (0x140a7c420) |
| Category | client |
| Attributes | 17 (0 partial) |

## Element nesting

Reconstructed from `FirstChild*` / `NextSibling*` chains. A leading `$name` marks a loop/helper variable that could not be resolved to a literal.

- `effectdummy > dummy`

## Element `(function parameter / root)`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `iconName` | `CString` | `m_strIcon` |  |  | `LoadXml`<br>0x140a7c420 | 164 |
| `minimapIconName` | `CStringA` | `m_strMinimapIcon` |  |  | `LoadXml`<br>0x140a7c420 | 165 |
| `shopIconName` | `CStringA` | `m_strShopIcon` |  |  | `LoadXml`<br>0x140a7c420 | 166 |
| `npcSoundStart` | `CStringA` | `m_strSoundStart` |  |  | `LoadXml`<br>0x140a7c420 | 167 |
| `npcSoundEnd` | `CStringA` | `m_strSoundEnd` |  |  | `LoadXml`<br>0x140a7c420 | 168 |
| `npcSoundDead` | `CStringA` | `m_strSoundDead` |  |  | `LoadXml`<br>0x140a7c420 | 169 |
| `regenEffect` | `CString` | `m_strRegenEffect` |  |  | `LoadXml`<br>0x140a7c420 | 170 |
| `deadEffect` | `CStringA` | `m_strDeadEffect` |  |  | `LoadXml`<br>0x140a7c420 | 171 |
| `damageEffect` | `CStringA` | `m_strDamageEffect` |  |  | `LoadXml`<br>0x140a7c420 | 172 |
| `createEffect` | `CStringA` | `m_strCreateEffect` |  |  | `LoadXml`<br>0x140a7c420 | 173 |
| `keepEffect` | `CStringA` | `m_strKeepEffect` |  |  | `LoadXml`<br>0x140a7c420 | 174 |
| `illust` | `CStringA` | `m_strIllust` |  |  | `LoadXml`<br>0x140a7c420 | 175 |
| `hpBar` | `bool` | `m_bHpBar` |  |  | `LoadXml`<br>0x140a7c420 | 176 |
| `attackDamage` | `bool` | `m_bAttackDamage` |  |  | `LoadXml`<br>0x140a7c420 | 177 |
| `nametag` | `bool` | `m_bNametag` |  |  | `LoadXml`<br>0x140a7c420 | 178 |
| `gender` | `int` | `m_nGender` |  |  | `LoadXml`<br>0x140a7c420 | 179 |

## Element `effectdummy > dummy`

| Attribute | C++ type | Field | Default | Enum | Reader | Line |
|---|---|---|---|---|---|---:|
| `name` | `CStringA` | `strName` |  |  | `LoadXml`<br>0x140a7c420 | 196 |
