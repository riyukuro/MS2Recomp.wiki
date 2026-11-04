# Send Premium opcode family

## PremiumClub

- Direction: client->server send
- KMS2 value: 0x8e
- GMS2 value: 0x8f
- Opcode status: confirmed
- Handler: `UIVIPDialog::vfunc_28` (src/ms2/client/ms2/uivipdialog.cpp:148; VA 0x140fb80f0)
- Layout status: partial
- Ordered fields: Encode1 2, Encode4 nBenefitId
- Opaque/helper calls: FUN_140710590, UIDialog::vfunc_28
- Evidence: UIVIPDialog,UIVIPGoodsShopDialog; send KMS 0x8e -> GMS 0x8f PremiumClub (shift +1); senders UIVIPDialog/UIVIPGoodsShopDialog
- Aliases: —

