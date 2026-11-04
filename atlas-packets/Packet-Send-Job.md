# Send Job opcode family

## Job

- Direction: client->server send
- KMS2 value: 0x25
- GMS2 value: 0x25
- Opcode status: confirmed
- Handler: `UISkillBookTreeDialog::RequestJob` (src/ms2/client/ms2/uiskillbookautodistributedialog.cpp:1180; VA 0x140ec9200)
- Layout status: partial
- Ordered fields: Encode1 , Encode2 , WriteBool 
- Opaque/helper calls: FUN_140710590, FUN_141276180, WorldService::GetInstance
- Evidence: CChangeJobComponent,JobSystemCli,UISkillBookTreeDialog; send KMS 0x25 -> GMS 0x25 Job (shift +0); senders JobSystemCli/CChangeJobComponent
- Aliases: —

