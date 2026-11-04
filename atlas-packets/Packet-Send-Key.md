# Send Key opcode family

## KeyTable

- Direction: client->server send
- KMS2 value: 0x3a
- GMS2 value: 0x3b
- Opcode status: confirmed
- Handler: `CKeyTable::SendKeyTableMode1` (src/ms2/client/ms2/keytable.cpp:377; VA 0x1414294e0)
- Layout status: partial
- Ordered fields: Encode1 1, Encode4 1, Encode4 nKey, Encode4 , Encode8 , Encode4 
- Opaque/helper calls: FUN_140710590
- Evidence: CKeyTable,FUN_14092f690,FUN_14092fac0,FUN_14092fef0,FUN_140930040,FUN_1409300a0; send KMS 0x3a -> GMS 0x3b KeyTable (shift +1); senders CKeyTable
- Aliases: —

