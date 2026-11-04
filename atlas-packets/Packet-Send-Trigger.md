# Send Trigger opcode family

## Trigger

- Direction: client->server send
- KMS2 value: 0x2f
- GMS2 value: 0x2f
- Opcode status: confirmed
- Handler: `CGuideActionServerTriggerEvent::vfunc_3` (src/ms2/client/ms2/guideaction.cpp:1272; VA 0x141385e60)
- Layout status: partial
- Ordered fields: WriteUInt8 9, WriteUInt8 1, WriteInt32 m_eventID
- Opaque/helper calls: FUN_140710590
- Evidence: CGuideActionServerTriggerEvent,CKeyTable,UICutSceneCinematic,UICutSceneMovie,UITriggerEditorDialog,UITypingGameDialog; send KMS 0x2f -> GMS 0x2f Trigger (shift +0); senders UITriggerEditorDialog/CGuideActionServerTriggerEvent
- Aliases: —

