# Recv Wedding opcode family

## Wedding

- Direction: server->client receive
- KMS2 value: 0x128
- GMS2 value: 0x12a
- Opcode status: by-model
- Handler: `WeddingManager::OnPacket` (src/ms2/client/ms2/weddingmanager.cpp:198; VA 0x141b83750)
- Layout status: partial
- Ordered fields: ReadUInt8 
- Opaque/helper calls: FUN_14036d570
- Evidence: game:FUN_1409eed90; user; shift 2
- Aliases: Marriage

## WeddingBillboard

- Direction: server->client receive
- KMS2 value: 0x12a
- GMS2 value: 0x12c
- Opcode status: by-model
- Handler: `UIWeddingBillboardDialog::FUN_140fc3300` (src/ms2/client/ms2/uiweddingbillboarddialog.cpp:215; VA 0x140fc3300)
- Layout status: partial
- Ordered fields: ReadUInt8 , ReadInt32 , ReadInt64 
- Opaque/helper calls: FUN_140fc3680, std::make_pair, std::sort
- Evidence: no dispatcher case; user; shift +2
- Aliases: —

