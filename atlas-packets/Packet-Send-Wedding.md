# Send Wedding opcode family

## Wedding

- Direction: client->server send
- KMS2 value: 0xba
- GMS2 value: 0xbc
- Opcode status: confirmed
- Handler: `WeddingManager::OnProposeAnswer` (src/ms2/client/ms2/weddingmanager.cpp:735; VA 0x141b89bd0)
- Layout status: partial
- Ordered fields: Encode1 4, Encode2 answer, Encode8 id
- Opaque/helper calls: FUN_140710590, FUN_140718370
- Evidence: UIWeddingDialog,UIWeddingGuestPageStranger,UIWeddingInvitationDialog,UIWeddingPageMessage,UIWeddingPageSkill,WeddingMana; send KMS 0xba -> GMS 0xbc Wedding (shift +2); senders WeddingManager; kms2 branch has FileHash here (one behind: exe sender is semantic)
- Aliases: Marriage

## WeddingBillboard

- Direction: client->server send
- KMS2 value: 0xbb
- GMS2 value: 0xbd
- Opcode status: confirmed
- Handler: `UIWeddingBillboardDialog::OnLoadComplete` (src/ms2/client/ms2/uiweddingbillboarddialog.cpp:153; VA 0x140fc2e70)
- Layout status: partial
- Ordered fields: Encode1 4, Encode4 0
- Opaque/helper calls: FUN_140710590, FUN_140bccd50, UIDialog::OnLoadComplete
- Evidence: UIWeddingBillboardDialog; send KMS 0xbb -> GMS 0xbd WeddingBillboard (shift +2); senders UIWeddingBillboardDialog; kms2 branch has Wedding here (one behind: exe sender is semantic)
- Aliases: —

