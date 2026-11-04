# Recv Bonus opcode family

## BonusGame

- Direction: server->client receive
- KMS2 value: 0x7c
- GMS2 value: 0x7e
- Opcode status: by-model
- Handler: `CRouletteCinematicComponent::vfunc_2` (src/ms2/client/ms2/cinematiccomponent.cpp:1217; VA 0x141081620)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140710590, FUN_141adc9e0, Unk_AkoCutscene::GetInstance
- Evidence: no dispatcher case; user; shift +2
- Aliases: RouletteGame

