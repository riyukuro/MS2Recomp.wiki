# Recv Quiz opcode family

## QuizEvent

- Direction: server->client receive
- KMS2 value: 0xc2
- GMS2 value: 0xc4
- Opcode status: confirmed
- Handler: `CSceneStateGame::OnQuizEvent` (src/ms2/client/ms2/scenestategame.cpp:4385; VA 0x141734b70)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14129a930
- Evidence: game:FUN_141734b70; user; shift 2; UIQuizDialog
- Aliases: —

