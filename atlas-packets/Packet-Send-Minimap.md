# Send Minimap opcode family

## MinimapPing

- Direction: client->server send
- KMS2 value: 0xb1
- GMS2 value: 0xb3
- Opcode status: confirmed
- Handler: `UIMinimapDialog::SendMinimapPing` (src/ms2/client/ms2/uiminimapentity.cpp:2544; VA 0x141a45020)
- Layout status: partial
- Ordered fields: —
- Opaque/helper calls: FUN_14020af60, FUN_140710590, FUN_141656a80, FUN_141a451b0, WorldService::GetInstance
- Evidence: UIMinimapDialog; send KMS 0xb1 -> GMS 0xb3 MinimapPing (shift +2); senders UIMinimapDialog; kms2 branch has ServerEnter here (one behind: exe sender is semantic)
- Aliases: —

