# Send Log opcode family

## LogSend

- Direction: client->server send
- KMS2 value: 0x55
- GMS2 value: 0x56
- Opcode status: confirmed
- Handler: `CBigDataLogSystem::SendStatistics` (src/ms2/client/ms2/bigdatalogsystem.cpp:173; VA 0x140a1fa00)
- Layout status: partial
- Ordered fields: WriteUInt8 0, WriteUInt8 1, WriteUInt8 3, WriteString strName, WriteFloat fAverage, WriteFloat fDeviation, WriteInt32 nCount, WriteFloat fMin, WriteFloat fMax
- Opaque/helper calls: FUN_140710590
- Evidence: CBigDataLogSystem; send KMS 0x55 -> GMS 0x56 LogSend (shift +1); senders CBigDataLogSystem
- Aliases: —

