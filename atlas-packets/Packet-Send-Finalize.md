# Send Finalize opcode family

## FinalizeReconnect

- Direction: client->server send
- KMS2 value: 0x8
- GMS2 value: 0x8
- Opcode status: by-model
- Handler: `COutPacketBuffer::RetransmitClientPackets` (src/ms2/commonfiles/clientreconnectionstructs.cpp:86; VA 0x140208ab0)
- Layout status: partial
- Ordered fields: WriteInt32 lastSequence, WriteInt32 m_sequence
- Opaque/helper calls: FUN_14020ba00, FUN_14020ba20, FUN_14020c070, FUN_141267410
- Evidence: COutPacketBuffer; shift +0
- Aliases: —

