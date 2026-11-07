# Recv Story opcode family

## StoryBook

- Direction: server->client receive
- KMS2 value: 0x88
- GMS2 value: 0x8a
- Opcode status: by-model
- Handler: `UICartoonDialog::OnBookPacket` (src/ms2/client/ms2/uicameraeditdialog.cpp:725; VA 0x1418dfc60)
- Layout status: partial
- Ordered fields: ReadInt32 
- Opaque/helper calls: CStoryBookTable::GetInstance, FUN_141924630
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

