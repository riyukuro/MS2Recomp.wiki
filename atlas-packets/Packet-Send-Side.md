# Send Side opcode family

## SidePopup

- Direction: client->server send
- KMS2 value: 0xb6
- GMS2 value: 0xb8
- Opcode status: confirmed
- Handler: `UISidePopupTalk::vfunc_28` (src/ms2/client/ms2/uisidepopuptalk_1.cpp:107; VA 0x140e87420)
- Layout status: partial
- Ordered fields: Encode1 1
- Opaque/helper calls: FUN_140710590, FUN_140718370, FUN_140e886f0, FUN_1411a4f40, FUN_1411a6060, FUN_141276180, FUN_141bd0cc0, FUN_1422b8d30, UIHeadUpDisplay::vfunc_28
- Evidence: UISidePopupTalk; send KMS 0xb6 -> GMS 0xb8 SidePopup (shift +2); senders UISidePopupTalk; kms2 branch has SystemInfo here (one behind: exe sender is semantic)
- Aliases: FieldWar

