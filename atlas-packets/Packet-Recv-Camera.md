# Recv Camera opcode family

## CameraInterpolation

- Direction: server->client receive
- KMS2 value: 0xf2
- GMS2 value: 0xf4
- Opcode status: by-model
- Handler: `CSceneStateGame::FUN_14173a5b0` (src/ms2/client/ms2/scenestategame.cpp:4060; VA 0x14173a5b0)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_140ad4b90
- Evidence: game:FUN_14173a5b0; user; shift 2
- Aliases: SetCamera

