# Send Personal opcode family

## PersonalInfoAgreement

- Direction: client->server send
- KMS2 value: 0xc0
- GMS2 value: 0xc2
- Opcode status: confirmed
- Handler: `CPersonalInfoAgreement::SendAgreement` (src/ms2/client/ms2/gameoptionstruct.cpp:3431; VA 0x141261dd0)
- Layout status: partial
- Ordered fields: Encode4 nGroup, Encode4 m_nFlags
- Opaque/helper calls: FUN_140710590
- Evidence: CPersonalInfoAgreement::SendAgreement 0x141261dd0 sends group + flags; KMS-only; shift +2
- Aliases: —

