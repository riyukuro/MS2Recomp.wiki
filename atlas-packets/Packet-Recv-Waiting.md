# Recv Waiting opcode family

## WaitingTicketUpdate

- Direction: server->client receive
- KMS2 value: 0xb4
- GMS2 value: 0xb6
- Opcode status: confirmed
- Handler: `CSceneStateMulti::OnWaitingTicketUpdate` (src/ms2/client/ms2/scenestatemulti.cpp:733; VA 0x14174f8d0)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: FUN_1406516b0, FUN_140d73c60, FUN_140d73d20, FUN_14136f520, FUN_14151f890, FUN_1419f8470
- Evidence: multi:FUN_14174f8d0; user; shift 2; waitingticketdialog
- Aliases: —

