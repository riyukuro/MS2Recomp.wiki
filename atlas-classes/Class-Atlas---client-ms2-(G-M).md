# Client gameplay (src/ms2/client/ms2) (G - M)

[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2) · 141 classes.

The vftable tables are the exe RTTI slot tables, one per subobject offset. `In source` is yes when the target VA is an explicit source slot address or the symbol names a virtual declared by the source class. Source virtual declarations are kept on their own table; inherited slots are not repeated.

## GameEventCustomTriggerStringCli

**class** · size 0x100 (scan) · bases `GameEventCustomTriggerString` (source) · vftable `0x142e20ce8` · source `src/ms2/client/ms2/gameeventcli.h:238` · status partial

RTTI `GameEventCustomTriggerStringCli` · TD `0x143a74d50` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventCustomTriggerString` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20ce8` · subobject +0x0 · 10 slots

COL `0x14326d938` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9bf0` | `GameEventCustomTriggerStringCli::`<br>`~GameEventCustomTriggerStringCli` | - |
| 1 | `0x140ce5f30` | `GameEventCustomTriggerStringCli::GetTypeName` | yes |
| 2 | `0x1403d01c0` | `GameEventCustomTriggerString::vfunc_2` | yes |
| 3 | `0x1403d0360` | `GameEventCustomTriggerString::vfunc_3` | yes |
| 4 | `0x1403d03a0` | `GameEventCustomTriggerString::vfunc_4` | yes |
| 5 | `0x140ce5f80` | `GameEventCustomTriggerStringCli::OnStart` | yes |
| 6 | `0x140ce6080` | `GameEventCustomTriggerStringCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventCustomTriggerStringCli@@6B@`

## GameEventDTRewardCli

**class** · size 0xf0 (scan) · bases `GameEventDTReward` (source) · vftable `0x142e207b0` · source `src/ms2/client/ms2/gameeventcli.h:60` · status partial

RTTI `GameEventDTRewardCli` · TD `0x143a74a58` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventDTReward` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e207b0` · subobject +0x0 · 10 slots

COL `0x14326d050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9c30` | `GameEventDTRewardCli::~GameEventDTRewardCli` | - |
| 1 | `0x140ce2d90` | `GameEventDTRewardCli::GetTypeName` | yes |
| 2 | `0x14041b280` | `GameEventDTReward::vfunc_2` | yes |
| 3 | `0x14041b3c0` | `GameEventDTReward::vfunc_3` | yes |
| 4 | `0x14041b490` | `GameEventDTReward::vfunc_4` | yes |
| 5 | `0x140ce2de0` | `GameEventDTRewardCli::OnStart` | yes |
| 6 | `0x140ce2f30` | `GameEventDTRewardCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDTRewardCli@@6B@`

## GameEventDungeonExtraRewardCli

**class** · size 0x118 (scan) · bases `GameEventDungeonExtraReward` (source) · vftable `0x142e20a28` · source `src/ms2/client/ms2/gameeventcli.h:160` · status partial

RTTI `GameEventDungeonExtraRewardCli` · TD `0x143a74bc8` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventDungeonExtraReward` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20a28` · subobject +0x0 · 10 slots

COL `0x14326d478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9c70` | `GameEventDungeonExtraRewardCli::`<br>`~GameEventDungeonExtraRewardCli` | - |
| 1 | `0x140ce46a0` | `GameEventDungeonExtraRewardCli::GetTypeName` | yes |
| 2 | `0x1403c0ae0` | `GameEventDungeonExtraReward::vfunc_2` | yes |
| 3 | `0x1403c0ca0` | `GameEventDungeonExtraReward::vfunc_3` | yes |
| 4 | `0x1403c0ce0` | `GameEventDungeonExtraReward::vfunc_4` | yes |
| 5 | `0x140ce46f0` | `GameEventDungeonExtraRewardCli::OnStart` | yes |
| 6 | `0x140ce4730` | `GameEventDungeonExtraRewardCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventDungeonExtraRewardCli@@6B@`

## GameEventEventFieldPopupCli

**class** · size 0xd8 (scan) · bases `GameEventEventFieldPopup` (source) · vftable `0x142e20758` · source `src/ms2/client/ms2/gameeventcli.h:51` · status partial

RTTI `GameEventEventFieldPopupCli` · TD `0x143a74a20` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventEventFieldPopup` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20758` · subobject +0x0 · 10 slots

COL `0x14326cfb8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9cb0` | `GameEventEventFieldPopupCli::`<br>`~GameEventEventFieldPopupCli` | - |
| 1 | `0x140ce2c00` | `GameEventEventFieldPopupCli::GetTypeName` | yes |
| 2 | `0x1403bf5b0` | `GameEventEventFieldPopup::vfunc_2` | yes |
| 3 | `0x1403bf5e0` | `GameEventEventFieldPopup::vfunc_3` | yes |
| 4 | `0x1403bf630` | `GameEventEventFieldPopup::vfunc_4` | yes |
| 5 | `0x140ce2c50` | `GameEventEventFieldPopupCli::OnStart` | yes |
| 6 | `0x140ce2cd0` | `GameEventEventFieldPopupCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventEventFieldPopupCli@@6B@`

## GameEventGameMenuPopupCli

**class** · size 0xe0 (scan) · bases `GameEventGameMenuPopup` (source) · vftable `0x142e20700` · source `src/ms2/client/ms2/gameeventcli.h:42` · status partial

RTTI `GameEventGameMenuPopupCli` · TD `0x143a749f0` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventGameMenuPopup` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20700` · subobject +0x0 · 10 slots

COL `0x14326cf20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9cf0` | `GameEventGameMenuPopupCli::`<br>`~GameEventGameMenuPopupCli` | - |
| 1 | `0x140ce2a50` | `GameEventGameMenuPopupCli::GetTypeName` | yes |
| 2 | `0x1403bf300` | `GameEventGameMenuPopup::vfunc_2` | yes |
| 3 | `0x1403bf350` | `GameEventGameMenuPopup::vfunc_3` | yes |
| 4 | `0x1403bf3c0` | `GameEventGameMenuPopup::vfunc_4` | yes |
| 5 | `0x140ce2aa0` | `GameEventGameMenuPopupCli::OnStart` | yes |
| 6 | `0x140ce2b10` | `GameEventGameMenuPopupCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventGameMenuPopupCli@@6B@`

## GameEventItemBuffCli

**class** · size 0xd8 (scan) · bases `GameEventItemBuff` (source) · vftable `0x142e209d0` · source `src/ms2/client/ms2/gameeventcli.h:150` · status partial

RTTI `GameEventItemBuffCli` · TD `0x143a74b98` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventItemBuff` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e209d0` · subobject +0x0 · 10 slots

COL `0x14326d3e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9d30` | `GameEventItemBuffCli::~GameEventItemBuffCli` | - |
| 1 | `0x140ce4390` | `GameEventItemBuffCli::GetTypeName` | yes |
| 2 | `0x1403bcd70` | `GameEventItemBuff::vfunc_2` | yes |
| 3 | `0x1403bce90` | `GameEventItemBuff::vfunc_3` | yes |
| 4 | `0x1403bcee0` | `GameEventItemBuff::vfunc_4` | yes |
| 5 | `0x140ce4420` | `GameEventItemBuffCli::OnStart` | yes |
| 6 | `0x140ce44d0` | `GameEventItemBuffCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventItemBuffCli@@6B@`

## GameEventLongTermAttendGiftCli

**class** · size 0xe8 (scan) · bases `GameEventLongTermAttendGift` (source) · vftable `0x142e20da0` · source `src/ms2/client/ms2/gameeventcli.h:261` · status partial

RTTI `GameEventLongTermAttendGiftCli` · TD `0x143a74dc0` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventLongTermAttendGift` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20da0` · subobject +0x0 · 10 slots

COL `0x14326da68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9d70` | `GameEventLongTermAttendGiftCli::`<br>`~GameEventLongTermAttendGiftCli` | - |
| 1 | `0x140ce78d0` | `GameEventLongTermAttendGiftCli::GetTypeName` | yes |
| 2 | `0x1403d6190` | `GameEventLongTermAttendGift::vfunc_2` | yes |
| 3 | `0x1403d6860` | `GameEventLongTermAttendGift::vfunc_3` | yes |
| 4 | `0x1403d68d0` | `GameEventLongTermAttendGift::vfunc_4` | yes |
| 5 | `0x140ce7920` | `GameEventLongTermAttendGiftCli::OnStart` | yes |
| 6 | `0x140ce7980` | `GameEventLongTermAttendGiftCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventLongTermAttendGiftCli@@6B@`

## GameEventMeratMarketNoticeCli

**class** · size 0xd8 (scan) · bases `GameEventMeratMarketNotice` (source) · vftable `0x142e20a80` · source `src/ms2/client/ms2/gameeventcli.h:169` · status partial

RTTI `GameEventMeratMarketNoticeCli` · TD `0x143a74c00` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventMeratMarketNotice` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20a80` · subobject +0x0 · 10 slots

COL `0x14326d510` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9db0` | `GameEventMeratMarketNoticeCli::`<br>`~GameEventMeratMarketNoticeCli` | - |
| 1 | `0x140ce47d0` | `GameEventMeratMarketNoticeCli::GetTypeName` | yes |
| 2 | `0x1403c2e30` | `GameEventMeratMarketNotice::vfunc_2` | yes |
| 3 | `0x1403c2e70` | `GameEventMeratMarketNotice::vfunc_3` | yes |
| 4 | `0x1403c2ec0` | `GameEventMeratMarketNotice::vfunc_4` | yes |
| 5 | `0x140ce4820` | `GameEventMeratMarketNoticeCli::OnStart` | yes |
| 6 | `0x140ce48c0` | `GameEventMeratMarketNoticeCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventMeratMarketNoticeCli@@6B@`

## GameEventOntimeCli

**class** · size 0xe0 (scan) · bases `GameEventOntime` (source) · vftable `0x142e206a8` · source `src/ms2/client/ms2/gameeventcli.h:33` · status partial

RTTI `GameEventOntimeCli` · TD `0x143a749c0` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventOntime` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e206a8` · subobject +0x0 · 10 slots

COL `0x14326ce88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9df0` | `GameEventOntimeCli::~GameEventOntimeCli` | - |
| 1 | `0x140ce2850` | `GameEventOntimeCli::GetTypeName` | yes |
| 2 | `0x1403bd6c0` | `GameEventOntime::vfunc_2` | yes |
| 3 | `0x1403bdb80` | `GameEventOntime::vfunc_3` | yes |
| 4 | `0x1403bdbe0` | `GameEventOntime::vfunc_4` | yes |
| 5 | `0x140ce28a0` | `GameEventOntimeCli::OnStart` | yes |
| 6 | `0x140ce29a0` | `GameEventOntimeCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventOntimeCli@@6B@`

## GameEventRpsCli

**class** · size 0xe0 (scan) · bases `GameEventRps` (source) · vftable `0x142e20c38` · source `src/ms2/client/ms2/gameeventcli.h:220` · status partial

RTTI `GameEventRpsCli` · TD `0x143a74cf8` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventRps` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20c38` · subobject +0x0 · 10 slots

COL `0x14326d808` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9e30` | `GameEventRpsCli::~GameEventRpsCli` | - |
| 1 | `0x140ce5740` | `GameEventRpsCli::GetTypeName` | yes |
| 2 | `0x1403ce900` | `GameEventRps::vfunc_2` | yes |
| 3 | `0x1403ceb70` | `GameEventRps::vfunc_3` | yes |
| 4 | `0x1403cebe0` | `GameEventRps::vfunc_4` | yes |
| 5 | `0x140ce5790` | `GameEventRpsCli::OnStart` | yes |
| 6 | `0x140ce5990` | `GameEventRpsCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventRpsCli@@6B@`

## GameEventSaleAutoFishingCli

**class** · size 0xe0 (scan) · bases `GameEventSaleAutoFishing` (source) · vftable `0x142e20808` · source `src/ms2/client/ms2/gameeventcli.h:70` · status partial

RTTI `GameEventSaleAutoFishingCli` · TD `0x143a74a88` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventSaleAutoFishing` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20808` · subobject +0x0 · 10 slots

COL `0x14326d0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9e70` | `GameEventSaleAutoFishingCli::`<br>`~GameEventSaleAutoFishingCli` | - |
| 1 | `0x140ce3090` | `GameEventSaleAutoFishingCli::GetTypeName` | yes |
| 2 | `0x1403bf810` | `GameEventSaleAutoFishing::vfunc_2` | yes |
| 3 | `0x1403bf860` | `GameEventSaleAutoFishing::vfunc_3` | yes |
| 4 | `0x1403bf8d0` | `GameEventSaleAutoFishing::vfunc_4` | yes |
| 5 | `0x140ce30e0` | `GameEventSaleAutoFishingCli::OnStart` | yes |
| 6 | `0x140ce3110` | `GameEventSaleAutoFishingCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleAutoFishingCli@@6B@`

## GameEventSaleAutoPlayInstrumentCli

**class** · size 0xe0 (scan) · bases `GameEventSaleAutoPlayInstrument` (source) · vftable `0x142e20860` · source `src/ms2/client/ms2/gameeventcli.h:79` · status partial

RTTI `GameEventSaleAutoPlayInstrumentCli` · TD `0x143a74ac0` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventSaleAutoPlayInstrument` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20860` · subobject +0x0 · 10 slots

COL `0x14326d180` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9eb0` | `GameEventSaleAutoPlayInstrumentCli::`<br>`~GameEventSaleAutoPlayInstrumentCli` | - |
| 1 | `0x140ce31a0` | `GameEventSaleAutoPlayInstrumentCli::`<br>`GetTypeName` | yes |
| 2 | `0x1403bfba0` | `GameEventSaleAutoPlayInstrument::vfunc_2` | yes |
| 3 | `0x1403bfbf0` | `GameEventSaleAutoPlayInstrument::vfunc_3` | yes |
| 4 | `0x1403bfc60` | `GameEventSaleAutoPlayInstrument::vfunc_4` | yes |
| 5 | `0x140ce31f0` | `GameEventSaleAutoPlayInstrumentCli::OnStart` | yes |
| 6 | `0x140ce3220` | `GameEventSaleAutoPlayInstrumentCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSaleAutoPlayInstrumentCli@@6B@`

## GameEventSnowmanCli

**class** · size 0xe8 (scan) · bases `GameEventSnowman` (source) · vftable `0x142e20be0` · source `src/ms2/client/ms2/gameeventcli.h:210` · status partial

RTTI `GameEventSnowmanCli` · TD `0x143a74cc8` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventSnowman` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20be0` · subobject +0x0 · 10 slots

COL `0x14326d770` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9ef0` | `GameEventSnowmanCli::~GameEventSnowmanCli` | - |
| 1 | `0x140ce5420` | `GameEventSnowmanCli::GetTypeName` | yes |
| 2 | `0x1403cdd50` | `GameEventSnowman::vfunc_2` | yes |
| 3 | `0x1403cdfe0` | `GameEventSnowman::vfunc_3` | yes |
| 4 | `0x1403ce070` | `GameEventSnowman::vfunc_4` | yes |
| 5 | `0x140ce5470` | `GameEventSnowmanCli::OnStart` | yes |
| 6 | `0x140ce55a0` | `GameEventSnowmanCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventSnowmanCli@@6B@`

## GameEventStringBoardCli

**class** · size 0xd8 (scan) · bases `GameEventStringBoard` (source) · vftable `0x142e20b88` · source `src/ms2/client/ms2/gameeventcli.h:201` · status partial

RTTI `GameEventStringBoardCli` · TD `0x143a74c98` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventStringBoard` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20b88` · subobject +0x0 · 10 slots

COL `0x14326d6d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9f30` | `GameEventStringBoardCli::`<br>`~GameEventStringBoardCli` | - |
| 1 | `0x140ce5240` | `GameEventStringBoardCli::GetTypeName` | yes |
| 2 | `0x14041ea50` | `GameEventStringBoard::vfunc_2` | yes |
| 3 | `0x14041eaa0` | `GameEventStringBoard::vfunc_3` | yes |
| 4 | `0x14041eb00` | `GameEventStringBoard::vfunc_4` | yes |
| 5 | `0x140ce5290` | `GameEventStringBoardCli::OnStart` | yes |
| 6 | `0x140ce5380` | `GameEventStringBoardCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventStringBoardCli@@6B@`

## GameEventTrafficOptimizerCli

**class** · size 0xf0 (scan) · bases `GameEventTrafficOptimizer` (source) · vftable `0x142e20978` · source `src/ms2/client/ms2/gameeventcli.h:139` · status partial

RTTI `GameEventTrafficOptimizerCli` · TD `0x143a74b60` · 1 RTTI vftables, 10 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventTrafficOptimizer` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xd0 | `ATL::CAtlArray<unsigned>` | `m_values` | the 7 traffic limits |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(Unk_GEIn* in)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20978` · subobject +0x0 · 10 slots

COL `0x14326d348` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9f70` | `GameEventTrafficOptimizerCli::`<br>`~GameEventTrafficOptimizerCli` | - |
| 1 | `0x140ce4130` | `GameEventTrafficOptimizerCli::GetTypeName` | yes |
| 2 | `0x1403bff20` | `GameEventTrafficOptimizer::vfunc_2` | yes |
| 3 | `0x1402e2190` | `GameEvent::vfunc_3` | yes |
| 4 | `0x140ce42b0` | `GameEventTrafficOptimizerCli::vfunc_4` | yes |
| 5 | `0x140ce41d0` | `GameEventTrafficOptimizerCli::OnStart` | yes |
| 6 | `0x140ce4250` | `GameEventTrafficOptimizerCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1403bff50` | `GameEventTrafficOptimizer::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventTrafficOptimizerCli@@6B@`

## GameEventUpdateStringCli

**class** · size 0xd8 (scan) · bases `GameEventUpdateString` (source) · vftable `0x142e20ad8` · source `src/ms2/client/ms2/gameeventcli.h:178` · status partial

RTTI `GameEventUpdateStringCli` · TD `0x143a74c38` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventUpdateString` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20ad8` · subobject +0x0 · 10 slots

COL `0x14326d5a8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9fb0` | `GameEventUpdateStringCli::`<br>`~GameEventUpdateStringCli` | - |
| 1 | `0x140ce49d0` | `GameEventUpdateStringCli::GetTypeName` | yes |
| 2 | `0x1403c4540` | `GameEventUpdateString::vfunc_2` | yes |
| 3 | `0x1403c45a0` | `GameEventUpdateString::vfunc_3` | yes |
| 4 | `0x1403c45f0` | `GameEventUpdateString::vfunc_4` | yes |
| 5 | `0x140ce4a20` | `GameEventUpdateStringCli::OnStart` | yes |
| 6 | `0x140ce4c50` | `GameEventUpdateStringCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventUpdateStringCli@@6B@`

## GameEventWorldmapIconCli

**class** · size 0xd8 (scan) · bases `GameEventWorldmapIcon` (source) · vftable `0x142e20b30` · source `src/ms2/client/ms2/gameeventcli.h:192` · status partial

RTTI `GameEventWorldmapIconCli` · TD `0x143a74c68` · 1 RTTI vftables, 10 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameEventWorldmapIcon` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GameEvent` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `ClassObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `GetTypeName` | - | `virtual CStringW GetTypeName()` |
| 1 | own | `OnStart` | - | `virtual void OnStart()` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |

### Vftable `0x142e20b30` · subobject +0x0 · 10 slots

COL `0x14326d640` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140ce9ff0` | `GameEventWorldmapIconCli::`<br>`~GameEventWorldmapIconCli` | - |
| 1 | `0x140ce4db0` | `GameEventWorldmapIconCli::GetTypeName` | yes |
| 2 | `0x1403c82c0` | `GameEventWorldmapIcon::vfunc_2` | yes |
| 3 | `0x1403c8320` | `GameEventWorldmapIcon::vfunc_3` | yes |
| 4 | `0x1403c8370` | `GameEventWorldmapIcon::vfunc_4` | yes |
| 5 | `0x140ce4e00` | `GameEventWorldmapIconCli::OnStart` | yes |
| 6 | `0x140ce5010` | `GameEventWorldmapIconCli::vfunc_6` | yes |
| 7 | `0x1402e2220` | `GameEvent::vfunc_7` | yes |
| 8 | `0x1402e5510` | `GameEvent::vfunc_8` | yes |
| 9 | `0x1402e2580` | `GameEvent::vfunc_9` | yes |

Vftable symbol(s): `??_7GameEventWorldmapIconCli@@6B@`

## GameObject

**class** · size 0x140 (pin) · bases `efd::IBase`, `NiActorManager::CallbackObject` (source) · vftable `0x142ec6070` (base subobject) · source `src/ms2/client/ms2/gameobject.h:64` · status full

RTTI `GameObject` · TD `0x143a69fc8` · 2 RTTI vftables, 63 slots · 57 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 3 | `NiActorManager::`<br>`CallbackObject` | 8 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `double` | `m_unk_18` | creation time<br>(worldservice_1.cpp) |
| +0x20 | `double` | `m_dUnk20` | = 0.5 |
| +0x28 | `efd::Point3` | `m_pos28` | = (FLT_MAX x3), returned by<br>vfunc_18 |
| +0x34 | `efd::Point3` | `m_pos34` | = (FLT_MAX x3), returned by<br>vfunc_20 |
| +0x40 | `int` | `m_unk_40` | returned by vfunc_25 |
| +0x48 | `MS2Ptr<`<br>`CAnimationManager>` | `m_spAnimMgr` | (init 0x14123eb30, assign<br>0x14123ec40) |
| +0x58 | `efd::SmartPointer<`<br>`CObjectShadow>` | `m_spShadow` | (init 0x14123ea80(p,0),<br>dtor 0x14123ebb0) |
| +0x60 | `MS2Ptr<Unk_GoField>` | `m_spField` | (init 0x14123eb50, dtor<br>0x14123ebe0) |
| +0x70 | `int` | `m_unk_70` |  |
| +0x80 | `void*` | `m_unk_80` |  |
| +0x88 | `CString` | `m_str88` |  |
| +0x90 | `CString` | `m_str90` |  |
| +0x98 | `NiPoint3` | `m_pos98` | = NiPoint3::ZERO<br>(0x143b01a60) |
| +0xa4 | `float` | `m_fScaleA4` | = 1.0 |
| +0xa8 | `float` | `m_fScaleA8` | = 1.0 |
| +0xac | `float` | `m_fScaleAC` | = 1.0 |
| +0xb0 | `int` | `m_unk_b0` |  |
| +0xb4 | `int` | `m_unk_b4` |  |
| +0xb8 | `bool` | `m_bUnkB8` | = 1 |
| +0xbc | `float` | `m_unk_bc` | (FUN_14123daa0) |
| +0xc0 | `float` | `m_unk_c0` | (FUN_14123db60) |
| +0xc4 | `float` | `m_unk_c4` | set by vfunc_45 |
| +0xc8 | `int` | `m_unk_c8` |  |
| +0xcc | `int` | `m_unk_cc` |  |
| +0xd0 | `int` | `m_unk_d0` |  |
| +0xd8 | `ATL::CRBMap<CString,`<br>`int>` | `m_mapD8` | (ctor 0x141205140(p,10),<br>dtor 0x141205470) |
| +0x108 | `float` | `m_unk_108` |  |
| +0x10c | `bool` | `m_bUnk10C` |  |
| +0x110 | `float` | `m_fUnk110` | = 20.0 |
| +0x114 | `float` | `m_fUnk114` | = 100.0 |
| +0x118 | `int` | `m_unk_118` |  |
| +0x11c | `int` | `m_unk_11c` |  |
| +0x120 | `std::map<unsigned int,`<br>`int>` | `m_map120` | (ctor 0x140a41e00, dtor<br>0x140a41ed0) |
| +0x130 | `CMeshUpdateGate*` | `m_pUnk130` | new 0x18 (ctor<br>0x14176f2a0), deleted via<br>0x14123ed90(p,1) |
| +0x138 | `bool` | `m_bUnk138` | = 1 (tested by vfunc_55) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameObject` | `0x14123b770` | `virtual ~GameObject()` |
| 1 | own | `AnimActivated` | `0x14123d5a0` | `virtual void AnimActivated(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 2 | own | `AnimDeactivated` | `0x14123d5c0` | `virtual void`<br>`AnimDeactivated(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 3 | own | `AnimCompleted` | `0x14123d5e0` | `virtual void AnimCompleted(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 4 | own | `TextKeyEvent` | `0x14123d600` | `virtual void TextKeyEvent(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`const NiFixedString&`<br>`kTextKey, const`<br>`NiTextKeyMatch*`<br>`pkMatchObject,`<br>`NiControllerSequenc` |
| 5 | own | `EndOfSequence` | `0x14123d620` | `virtual void EndOfSequence(`<br>`NiActorManager* pkManager,`<br>`NiActorManager::`<br>`SequenceID eSequenceID,`<br>`NiControllerSequence*`<br>`pkSeq, float fEventTime)` |
| 9 | own | `vfunc_9` | `0x14123b8d0` | `virtual void vfunc_9(`<br>`void* p)` |
| 10 | own | `vfunc_10` | `0x14123b970` | `virtual int vfunc_10()` |
| 11 | own | `vfunc_11` | `0x14123b9b0` | `virtual int vfunc_11()` |
| 12 | own | `vfunc_12` | `0x14123b9d0` | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | `0x14123b9f0` | `virtual void vfunc_13(`<br>`void* a, efd::Category`<br>`cat)` |
| 14 | own | `vfunc_14` | `0x14123ba60` | `virtual void vfunc_14()` |
| 15 | own | `vfunc_15` | `0x14123bb10` | `virtual void vfunc_15()` |
| 16 | own | `vfunc_16` | `0x14123bb20` | `virtual void vfunc_16()` |
| 17 | own | `vfunc_17` | `0x14123bec0` | `virtual NiPoint3 vfunc_17(`<br>`)` |
| 18 | own | `vfunc_18` | `0x14123c120` | `virtual NiPoint3 vfunc_18(`<br>`)` |
| 19 | own | `vfunc_19` | `0x14123c150` | `virtual void vfunc_19(`<br>`efd::Point3 kPos)` |
| 20 | own | `vfunc_20` | `0x14123c1c0` | `virtual NiPoint3 vfunc_20(`<br>`)` |
| 21 | own | `vfunc_21` | `0x14123c1f0` | `virtual void vfunc_21(`<br>`efd::Point3 kDir)` |
| 22 | own | `vfunc_22` | `0x14123c3a0` | `virtual void vfunc_22(`<br>`efd::Point3 kPos)` |
| 23 | own | `vfunc_23` | `0x14123c5c0` | `virtual void vfunc_23(int`<br>`n)` |
| 26 | own | `vfunc_26` | `0x14123c740` | `virtual Unk_GoAttachment*`<br>`vfunc_26()` |
| 27 | own | `vfunc_27` | `0x14123c750` | `virtual void vfunc_27(`<br>`ATL::CAtlArray<`<br>`Unk_GoAnchorPtr>& kArr)` |
| 28 | own | `vfunc_28` | `0x14123c770` | `virtual void vfunc_28(`<br>`void* p)` |
| 29 | own | `vfunc_29` | `0x14123c790` | `virtual int vfunc_29(`<br>`GameObject* pTarget, efd::`<br>`Point3* pOut)` |
| 30 | own | `vfunc_30` | `0x14123c9f0` | `virtual NiPoint3 vfunc_30(`<br>`GameObject* pTarget)` |
| 31 | own | `vfunc_31` | `0x14123cad0` | `virtual void vfunc_31(`<br>`bool b)` |
| 32 | own | `vfunc_32` | `0x14123cb90` | `virtual void vfunc_32(`<br>`bool b)` |
| 33 | own | `vfunc_33` | `0x14123cf10` | `virtual void vfunc_33(`<br>`void* a, void* b)` |
| 34 | own | `vfunc_34` | `0x14123cfb0` | `virtual void vfunc_34(`<br>`void* p)` |
| 35 | own | `vfunc_35` | `0x14123d040` | `virtual void vfunc_35(`<br>`void* p)` |
| 36 | own | `vfunc_36` | `0x14123d0e0` | `virtual int vfunc_36(`<br>`CString str, efd::Point3*`<br>`pOut)` |
| 37 | own | `vfunc_37` | `0x14123d220` | `virtual NiPoint3 vfunc_37(`<br>`)` |
| 38 | own | `vfunc_38` | `0x14123d250` | `virtual NiPoint3 vfunc_38(`<br>`const efd::Point3& kDir,`<br>`const efd::Point3& kPos,`<br>`float fRange)` |
| 39 | own | `vfunc_39` | `0x14123d640` | `virtual void vfunc_39()` |
| 40 | own | `vfunc_40` | `0x14123d650` | `virtual void vfunc_40(`<br>`float a, float b, float c,`<br>`float d)` |
| 41 | own | `vfunc_41` | `0x14123d750` | `virtual void vfunc_41(`<br>`NiAVObject* pNode, float f,`<br>`bool b)` |
| 42 | own | `vfunc_42` | `0x14123d6f0` | `virtual void vfunc_42(`<br>`float f, bool b)` |
| 43 | own | `vfunc_43` | `0x14123d9c0` | `virtual void vfunc_43(`<br>`float f)` |
| 44 | own | `vfunc_44` | `0x14123d9f0` | `virtual void vfunc_44(`<br>`void* p)` |
| 46 | own | `vfunc_46` | `0x14123da30` | `virtual float vfunc_46(`<br>`const efd::Point3& kPos)` |
| 47 | own | `vfunc_47` | `0x14123db10` | `virtual void vfunc_47(`<br>`bool b)` |
| 48 | own | `vfunc_48` | `0x14123dc10` | `virtual int vfunc_48()` |
| 49 | own | `vfunc_49` | `0x14123dd00` | `virtual void vfunc_49()` |
| 50 | own | `vfunc_50` | `0x14123dd10` | `virtual void vfunc_50()` |
| 51 | own | `vfunc_51` | `0x14123de70` | `virtual void vfunc_51(`<br>`efd::Point3* pOffset)` |
| 52 | own | `vfunc_52` | `0x14123dec0` | `virtual void vfunc_52(`<br>`double fTime)` |
| 53 | own | `vfunc_53` | `0x14123e1a0` | `virtual void vfunc_53(`<br>`float f)` |
| 54 | own | `vfunc_54` | `0x14123e220` | `virtual void vfunc_54(`<br>`float f)` |
| 55 | own | `vfunc_55` | `0x14123e450` | `virtual bool vfunc_55(`<br>`float a, float b)` |
| 56 | own | `vfunc_56` | `0x14123e3f0` | `virtual bool vfunc_56(`<br>`float f)` |

### Vftable `0x142ec6070` · subobject +0x0 · 57 slots

COL `0x14328d550` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f2f00` | `GameObject::DeleteThis` | - |
| 1 | `0x1409f2fe0` | `GameObject::IncRefCount` | yes |
| 2 | `0x1409f2ec0` | `GameObject::DecRefCount` | - |
| 3 | `0x1409f2fc0` | `GameObject::GetRefCount` | - |
| 4 | `0x14123efa0` | `GameObject::TypeCast` | - |
| 5 | `0x14123ef50` | `GameObject::TypeCast` | - |
| 6 | `0x14123ee30` | `GameObject::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x14123edd0` | `GameObject::~GameObject` | yes |
| 9 | `0x14123b8d0` | `GameObject::vfunc_9` | yes |
| 10 | `0x14123b970` | `GameObject::vfunc_10` | yes |
| 11 | `0x14123b9b0` | `GameObject::vfunc_11` | yes |
| 12 | `0x14123b9d0` | `GameObject::vfunc_12` | yes |
| 13 | `0x14123b9f0` | `GameObject::vfunc_13` | yes |
| 14 | `0x14123ba60` | `GameObject::vfunc_14` | yes |
| 15 | `0x14123bb10` | `GameObject::vfunc_15` | yes |
| 16 | `0x14123bb20` | `GameObject::vfunc_16` | yes |
| 17 | `0x14123bec0` | `GameObject::vfunc_17` | yes |
| 18 | `0x14123c120` | `GameObject::vfunc_18` | yes |
| 19 | `0x14123c150` | `GameObject::vfunc_19` | yes |
| 20 | `0x14123c1c0` | `GameObject::vfunc_20` | yes |
| 21 | `0x14123c1f0` | `GameObject::vfunc_21` | yes |
| 22 | `0x14123c3a0` | `GameObject::vfunc_22` | yes |
| 23 | `0x14123c5c0` | `GameObject::vfunc_23` | yes |
| 24 | `0x1409f3020` | `GameObject::vfunc_24` | - |
| 25 | `0x1409f2fb0` | `GameObject::vfunc_25` | - |
| 26 | `0x14123c740` | `GameObject::vfunc_26` | yes |
| 27 | `0x14123c750` | `GameObject::vfunc_27` | yes |
| 28 | `0x14123c770` | `GameObject::vfunc_28` | yes |
| 29 | `0x14123c790` | `GameObject::vfunc_29` | yes |
| 30 | `0x14123c9f0` | `GameObject::vfunc_30` | yes |
| 31 | `0x14123cad0` | `GameObject::vfunc_31` | yes |
| 32 | `0x14123cb90` | `GameObject::vfunc_32` | yes |
| 33 | `0x14123cf10` | `GameObject::vfunc_33` | yes |
| 34 | `0x14123cfb0` | `GameObject::vfunc_34` | yes |
| 35 | `0x14123d040` | `GameObject::vfunc_35` | yes |
| 36 | `0x14123d0e0` | `GameObject::vfunc_36` | yes |
| 37 | `0x14123d220` | `GameObject::vfunc_37` | yes |
| 38 | `0x14123d250` | `GameObject::vfunc_38` | yes |
| 39 | `0x14123d640` | `GameObject::vfunc_39` | yes |
| 40 | `0x14123d650` | `GameObject::vfunc_40` | yes |
| 41 | `0x14123d750` | `GameObject::vfunc_41` | yes |
| 42 | `0x14123d6f0` | `GameObject::vfunc_42` | yes |
| 43 | `0x14123d9c0` | `GameObject::vfunc_43` | yes |
| 44 | `0x14123d9f0` | `GameObject::vfunc_44` | yes |
| 45 | `0x1409f3000` | `GameObject::vfunc_45` | - |
| 46 | `0x14123da30` | `GameObject::vfunc_46` | yes |
| 47 | `0x14123db10` | `GameObject::vfunc_47` | yes |
| 48 | `0x14123dc10` | `GameObject::vfunc_48` | yes |
| 49 | `0x14123dd00` | `GameObject::vfunc_49` | yes |
| 50 | `0x14123dd10` | `GameObject::vfunc_50` | yes |
| 51 | `0x14123de70` | `GameObject::vfunc_51` | yes |
| 52 | `0x14123dec0` | `GameObject::vfunc_52` | yes |
| 53 | `0x14123e1a0` | `GameObject::vfunc_53` | yes |
| 54 | `0x14123e220` | `GameObject::vfunc_54` | yes |
| 55 | `0x14123e450` | `GameObject::vfunc_55` | yes |
| 56 | `0x14123e3f0` | `GameObject::vfunc_56` | yes |

### Vftable `0x142ec6240` · subobject +0x8 · 6 slots

COL `0x14328d578` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14123ed80` | `GameObject::~GameObject` | yes |
| 1 | `0x14123d5a0` | `GameObject::AnimActivated` | yes |
| 2 | `0x14123d5c0` | `GameObject::AnimDeactivated` | yes |
| 3 | `0x14123d5e0` | `GameObject::AnimCompleted` | yes |
| 4 | `0x14123d600` | `GameObject::TextKeyEvent` | yes |
| 5 | `0x14123d620` | `GameObject::EndOfSequence` | yes |

Vftable symbol(s): `??_7GameObject@@6BIBase@efd@@@`, `??_7GameObject@@6BCallbackObject@NiActorManager@@@`

## GameObjectController

**class** · size 0xf8 (pin) · vftable unknown · source `src/ms2/client/ms2/gameobjectcontroller.h:30` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `NxMaterial*` | `m_pMaterial` | the shape material<br>(restitution 1) |
| +0x08 | `NxCapsuleController*` | `m_pController` |  |
| +0x10 | `NxControllerManager*` | `m_pManager` | CPhysXHelper::FUN_14168a750 |
| +0x18 | `GameObjectControllerHitReport` | `m_hitReport` |  |
| +0x50 | `NxGroupsMask` | `m_groupsMask` | all four words =<br>m_nGroups |
| +0x60 | `NxU32` | `m_nGroups` | active groups (0x389) |
| +0x64 | `NxU32` | `m_nCollisionFlags` | NXCC_COLLISION_* of the<br>last move |
| +0x68 | `float` | `m_fCenterOffset` | (capsule height / 2 +<br>radius) |
| +0x6c | `int` | `m_bJumping` |  |
| +0x70 | `float` | `m_fJumpSpeed` | initial vertical speed |
| +0x74 | `efd::Point3` | `m_kVelocity` | horizontal velocity of<br>the jump / fall |
| +0x80 | `int` | `m_bLift` |  |
| +0x84 | `float` | `m_fLiftTime` |  |
| +0x88 | `float` | `m_fLiftHeight` | current lift height |
| +0x8c | `float` | `m_fLiftDuration` |  |
| +0x90 | `float` | `m_fLiftPeak` |  |
| +0x94 | `float` | `m_fLiftBase` |  |
| +0x98 | `int` | `m_bLiftFalling` |  |
| +0xa0 | `egfPhysX::`<br>`EntityActorDataPtr` | `m_spActorData` | NxActor::userData of<br>the controller actor |
| +0xa8 | `Timer` | `m_kFallTimer` |  |
| +0xe0 | `NxU32` | `m_nIgnoreGroups` | groups left out of the<br>next moves (0x10 after<br>a ceiling hit) |
| +0xe4 | `float` | `m_fJumpTime` |  |
| +0xe8 | `float` | `m_fJumpHeight` |  |
| +0xec | `float` | `m_fJumpApex` | time of the jump apex<br>(2.0) |
| +0xf0 | `PCBase*` | `m_pOwner` |  |

## GameObjectControllerHitReport

**class** · size 0x38 (pin) · bases `NxUserControllerHitReport` (source) · vftable `0x142e23d40` · source `src/ms2/client/ms2/gameobjectcontrollerhitreport.h:19` · status full

RTTI `GameObjectControllerHitReport` · TD `0x143a75408` · 1 RTTI vftables, 3 slots · 3 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NxUserControllerHitReport` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `NxVec3` | `m_normal` | contact normal of the last shape hit |
| +0x18 | `egf::EntityPtr` | `m_entity` | egf entity owning the touched actor |
| +0x20 | `void*` | `m_pOther` | the other controller of the last<br>controller hit |
| +0x28 | `void*` | `m_p28` |  |
| +0x30 | `int` | `m_bHit` | 1 while m_entity is valid |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameObjectControllerHitReport` | `0x140cfada0` | `virtual`<br>`~GameObjectControllerHitReport(`<br>`)` |

### Vftable `0x142e23d40` · subobject +0x0 · 3 slots

COL `0x14326e830` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cfade0` | `GameObjectControllerHitReport::onShapeHit` | - |
| 1 | `0x140cfaec0` | `GameObjectControllerHitReport::`<br>`onControllerHit` | - |
| 2 | `0x140cfb160` | `GameObjectControllerHitReport::`<br>`~GameObjectControllerHitReport` | yes |

Vftable symbol(s): `??_7GameObjectControllerHitReport@@6B@`

## GameObjectEffectNifCtx

**class** · size 0x38 (pin) · bases `CPtred` (source) · vftable `0x142d49a20` · source `src/ms2/client/ms2/gameobjecteffectnifctx.h:12` · status partial

RTTI `GameObjectEffectNifCtx` · TD `0x143a5c190` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // gameobjecteffectnifctx.h - GameObjectEffectNifCtx (RTTI .?AVGameObjectEffectNifCtx@@, 0x38 bytes, CPtred): the description of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned` | `m_nGameOID` | xml "gameOID" |
| +0x20 | `CString` | `m_strNifPath` | "nifPath" |
| +0x28 | `bool` | `m_bOutline` | "isOutline" (true) |
| +0x2c | `float` | `m_fScale` | "scale" (1.0) |
| +0x30 | `float` | `m_fRotateZ` | "rotateZ" (0.0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GameObjectEffectNifCtx` | `0x140474960` | `virtual`<br>`~GameObjectEffectNifCtx(`<br>`) = default` |

### Vftable `0x142d49a20` · subobject +0x0 · 1 slots

COL `0x143238d68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140474990` | `GameObjectEffectNifCtx::`<br>`~GameObjectEffectNifCtx` | yes |

Vftable symbol(s): `??_7GameObjectEffectNifCtx@@6B@`

## GameObjectHitView

**struct** · size 0xc (comment) · bases `GameObject` (source) · vftable unknown · source `src/ms2/client/ms2/pc.cpp:879` · status full

flags: unit-local-view

## GameRanking::IResponse

**class** · size 0x28 (pin) · bases `CPtred` (source) · namespace `GameRanking` · vftable `0x142ddefe8` · source `src/ms2/client/ms2/gamerankingcli.h:426` · status partial

RTTI `IResponse` · TD `0x143a6da78` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `unsigned int` | `m_type` |  |
| +0x1c | `unsigned int` | `m_result` |  |
| +0x20 | `__int64` | `m_time` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Read` | `0x140b358d0` | `virtual int Read(CByteBuffer& s)` |

### Vftable `0x142ddefe8` · subobject +0x0 · 7 slots

COL `0x143260ae8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45c30` | `IResponse::GameRanking::~GameRanking` | - |
| 1 | `0x140b358d0` | `GameRanking::IResponse::Read` | yes |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49040` | `GameRanking::IResponse::GetRank` | - |
| 4 | `0x140b493b0` | `GameRanking::IResponse::Search` | - |
| 5 | `0x140b49370` | `GameRanking::IResponse::GetPage` | - |
| 6 | `0x140b45f70` | `GameRanking::IResponse::Merge` | - |

Vftable symbol(s): `??_7IResponse@GameRanking@@6B@`

## GameRanking::MyRank

**class** · size 0x30 (pin) · bases `IResponse` (source) · namespace `GameRanking` · vftable `0x142ddf028` · source `src/ms2/client/ms2/gamerankingcli.h:443` · status full

RTTI `MyRank` · TD `0x143a6daa8` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_rank` |  |

### Vftable `0x142ddf028` · subobject +0x0 · 7 slots

COL `0x143260b68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45c70` | `MyRank::GameRanking::~GameRanking` | - |
| 1 | `0x140b37290` | `GameRanking::MyRank::Read` | - |
| 2 | `0x140b4b690` | `GameRanking::IResponse::IsPercent` | - |
| 3 | `0x140b49050` | `GameRanking::MyRank::GetRank` | - |
| 4 | `0x140b493b0` | `GameRanking::IResponse::Search` | - |
| 5 | `0x140b49370` | `GameRanking::IResponse::GetPage` | - |
| 6 | `0x140b45f70` | `GameRanking::IResponse::Merge` | - |

Vftable symbol(s): `??_7MyRank@GameRanking@@6B@`

## GameRanking::MyRankPercent

**class** · size 0x30 (pin) · bases `IResponse` (source) · namespace `GameRanking` · vftable `0x142ddf068` · source `src/ms2/client/ms2/gamerankingcli.h:453` · status full

RTTI `MyRankPercent` · TD `0x143a6dad8` · 1 RTTI vftables, 7 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRanking::`<br>`IResponse` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `int` | `m_kind` |  |
| +0x2c | `int` | `m_rank` |  |

### Vftable `0x142ddf068` · subobject +0x0 · 7 slots

COL `0x143260bf0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45cb0` | `MyRankPercent::GameRanking::~GameRanking` | - |
| 1 | `0x140b37370` | `GameRanking::MyRankPercent::Read` | - |
| 2 | `0x140b4b6a0` | `GameRanking::MyRankPercent::IsPercent` | - |
| 3 | `0x140b49060` | `GameRanking::MyRankPercent::GetRank` | - |
| 4 | `0x140b493b0` | `GameRanking::IResponse::Search` | - |
| 5 | `0x140b49370` | `GameRanking::IResponse::GetPage` | - |
| 6 | `0x140b45f70` | `GameRanking::IResponse::Merge` | - |

Vftable symbol(s): `??_7MyRankPercent@GameRanking@@6B@`

## GameRanking::Page

**class** · size 0x60 (pin) · bases `CPtred` (source) · namespace `GameRanking` · vftable `0x142ddf4a8` · source `src/ms2/client/ms2/gamerankingcli.h:404` · status full

RTTI `Page` · TD `0x143a6da50` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_type` |  |
| +0x1c | `int` | `m_page` |  |
| +0x20 | `int` | `m_first` |  |
| +0x24 | `int` | `m_last` |  |
| +0x28 | `int` | `m_total` |  |
| +0x30 | `ATL::CRBMap<int, MS2Ptr<GameRankingItem::`<br>`IRankItem> >` | `m_items` |  |

### Vftable `0x142ddf4a8` · subobject +0x0 · 1 slots

COL `0x143260a68` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45cf0` | `Page::GameRanking::~GameRanking` | - |

Vftable symbol(s): `??_7Page@GameRanking@@6B@`

## GameRankingCategory

**class** · size 0x40 (pin) · bases `CPtred` (source) · vftable `0x142e49778` · source `src/ms2/client/ms2/uigamerankingdialog.h:35` · status full

RTTI `GameRankingCategory` · TD `0x143a79d98` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nId` | "categoryid" (sub categories: parent * 10 +<br>n) |
| +0x1c | `int` | `m_nParent` | parent category id (0 = top level) |
| +0x20 | `int` | `m_nSub` | sub id of the board (job / mode / boss id) |
| +0x24 | `int` | `m_nType` | board type (see the switch in AddCategory) |
| +0x28 | `CStringW` | `m_strLabel` |  |
| +0x30 | `CStringW` | `m_strImage` | icon image path |
| +0x38 | `CString` | `m_strUrl` | lower-cased url piece of the web guide |

### Vftable `0x142e49778` · subobject +0x0 · 1 slots

COL `0x143277668` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e370a0` | `GameRankingCategory::~GameRankingCategory` | - |

Vftable symbol(s): `??_7GameRankingCategory@@6B@`

## GameRankingItem::Arcade

**class** · size 0x58 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddef10` · source `src/ms2/client/ms2/gamerankingcli.h:176` · status full

RTTI `Arcade` · TD `0x143a6d868` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `int` | `m_3c` |  |
| - | `int` | `m_40` |  |
| - | `int` | `m_44` |  |
| - | `int` | `m_48` |  |
| +0x50 | `__int64` | `m_time` |  |

### Vftable `0x142ddef10` · subobject +0x0 · 2 slots

COL `0x1432605a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b44e30` | `Arcade::GameRankingItem::~GameRankingItem` | - |
| 1 | `0x140b33600` | `GameRankingItem::Arcade::Read` | - |

Vftable symbol(s): `??_7Arcade@GameRankingItem@@6B@`, `??_7Arcade@GameRanking@@6B@`

## GameRankingItem::BossColosseum

**class** · size 0x70 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddefd0` · source `src/ms2/client/ms2/gamerankingcli.h:320` · status full

RTTI `BossColosseum` · TD `0x143a6da18` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `int` | `m_3c` |  |
| - | `__int64` | `m_40` |  |
| - | `int` | `m_48` |  |
| - | `int` | `m_4c` |  |
| - | `int` | `m_50` |  |
| - | `__int64` | `m_58` |  |
| - | `__int64` | `m_60` |  |
| - | `int` | `m_68` |  |

### Vftable `0x142ddefd0` · subobject +0x0 · 2 slots

COL `0x1432609e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b44eb0` | `BossColosseum::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b35440` | `GameRankingItem::BossColosseum::Read` | - |

Vftable symbol(s): `??_7BossColosseum@GameRankingItem@@6B@`, `??_7BossColosseum@GameRanking@@6B@`

## GameRankingItem::BossDamageAmount

**class** · size 0x2f0 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddef58` · source `src/ms2/client/ms2/gamerankingcli.h:225` · status full

RTTI `BossDamageAmount` · TD `0x143a6d908` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_20` |  |
| +0x28 | `__int64` | `m_leaderId` |  |
| - | `int` | `m_30` |  |
| - | `__int64` | `m_38` |  |
| - | `__int64` | `m_40` |  |
| - | `__int64` | `m_48` |  |
| - | `__int64` | `m_50` |  |
| - | `__int64` | `m_58` |  |
| - | `int` | `m_60` |  |
| +0x68 | `__int64` | `m_time` |  |
| +0x70 | `BossKillPartyMember` | `m_members[10]` |  |

### Vftable `0x142ddef58` · subobject +0x0 · 2 slots

COL `0x143260738` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b44f30` | `BossDamageAmount::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b340d0` | `GameRankingItem::BossDamageAmount::Read` | - |

Vftable symbol(s): `??_7BossDamageAmount@GameRankingItem@@6B@`, `??_7BossDamageAmount@GameRanking@@6B@`

## GameRankingItem::BossDamageCount

**class** · size 0x48 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddef28` · source `src/ms2/client/ms2/gamerankingcli.h:194` · status full

RTTI `BossDamageCount` · TD `0x143a6d898` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `int` | `m_3c` |  |
| - | `int` | `m_40` |  |

### Vftable `0x142ddef28` · subobject +0x0 · 2 slots

COL `0x143260628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b44fb0` | `BossDamageCount::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b33900` | `GameRankingItem::BossDamageCount::Read` | - |

Vftable symbol(s): `??_7BossDamageCount@GameRankingItem@@6B@`, `??_7BossDamageCount@GameRanking@@6B@`

## GameRankingItem::BossDamageDate

**class** · size 0x2c8 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddef40` · source `src/ms2/client/ms2/gamerankingcli.h:209` · status full

RTTI `BossDamageDate` · TD `0x143a6d8d0` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_20` |  |
| - | `int` | `m_28` |  |
| +0x30 | `__int64` | `m_leaderId` |  |
| - | `__int64` | `m_38` |  |
| +0x40 | `__int64` | `m_time` |  |
| +0x48 | `BossKillPartyMember` | `m_members[10]` |  |

### Vftable `0x142ddef40` · subobject +0x0 · 2 slots

COL `0x1432606b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45030` | `BossDamageDate::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b33bb0` | `GameRankingItem::BossDamageDate::Read` | - |

Vftable symbol(s): `??_7BossDamageDate@GameRankingItem@@6B@`, `??_7BossDamageDate@GameRanking@@6B@`

## GameRankingItem::BossKillCount

**class** · size 0x48 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddeed0` · source `src/ms2/client/ms2/gamerankingcli.h:130` · status full

RTTI `BossKillCount` · TD `0x143a6d7b8` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `int` | `m_3c` |  |
| - | `int` | `m_40` |  |

### Vftable `0x142ddeed0` · subobject +0x0 · 2 slots

COL `0x143260410` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b450b0` | `BossKillCount::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b32da0` | `GameRankingItem::BossKillCount::Read` | - |

Vftable symbol(s): `??_7BossKillCount@GameRankingItem@@6B@`, `??_7BossKillCount@GameRanking@@6B@`

## GameRankingItem::BossKillPartyMember

**class** · size 0x40 (pin) · bases `CPtred` (source) · namespace `GameRankingItem` · vftable `0x142ddeee8` · source `src/ms2/client/ms2/gamerankingcli.h:146` · status full

RTTI `BossKillPartyMember` · TD `0x143a6d7f0` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `__int64` | `m_id` |  |
| +0x20 | `CStringW` | `m_name` |  |
| +0x28 | `CStringW` | `m_image` |  |
| +0x30 | `int` | `m_job` |  |
| +0x34 | `int` | `m_level` |  |
| - | `int` | `m_38` |  |

### Vftable `0x142ddeee8` · subobject +0x0 · 1 slots

COL `0x143260498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b450f0` | `BossKillPartyMember::GameRankingItem::`<br>`~GameRankingItem` | - |

Vftable symbol(s): `??_7BossKillPartyMember@GameRankingItem@@6B@`

## GameRankingItem::BossKillRecord

**class** · size 0x2c8 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddeef8` · source `src/ms2/client/ms2/gamerankingcli.h:160` · status full

RTTI `BossKillRecord` · TD `0x143a6d830` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_rank` |  |
| - | `__int64` | `m_20` |  |
| - | `int` | `m_28` |  |
| +0x30 | `__int64` | `m_leaderId` |  |
| - | `int` | `m_38` |  |
| +0x40 | `__int64` | `m_time` |  |
| +0x48 | `BossKillPartyMember` | `m_members[10]` |  |

### Vftable `0x142ddeef8` · subobject +0x0 · 2 slots

COL `0x143260518` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45170` | `BossKillRecord::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b33130` | `GameRankingItem::BossKillRecord::Read` | - |

Vftable symbol(s): `??_7BossKillRecord@GameRankingItem@@6B@`, `??_7BossKillRecord@GameRanking@@6B@`

## GameRankingItem::BossRumbleCount

**class** · size 0x48 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddef70` · source `src/ms2/client/ms2/gamerankingcli.h:247` · status full

RTTI `BossRumbleCount` · TD `0x143a6d940` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `int` | `m_3c` |  |
| - | `int` | `m_40` |  |

### Vftable `0x142ddef70` · subobject +0x0 · 2 slots

COL `0x1432607c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b451f0` | `BossRumbleCount::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b34780` | `GameRankingItem::BossRumbleCount::Read` | - |

Vftable symbol(s): `??_7BossRumbleCount@GameRankingItem@@6B@`, `??_7BossRumbleCount@GameRanking@@6B@`

## GameRankingItem::BossRumbleRecord

**class** · size 0x60 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddef88` · source `src/ms2/client/ms2/gamerankingcli.h:262` · status full

RTTI `BossRumbleRecord` · TD `0x143a6d978` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_20` |  |
| - | `int` | `m_28` |  |
| - | `__int64` | `m_30` |  |
| - | `CStringW` | `m_38` |  |
| - | `CStringW` | `m_40` |  |
| - | `int` | `m_48` |  |
| - | `int` | `m_4c` |  |
| - | `int` | `m_50` |  |
| +0x58 | `__int64` | `m_time` |  |

### Vftable `0x142ddef88` · subobject +0x0 · 2 slots

COL `0x143260848` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45270` | `BossRumbleRecord::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b34a20` | `GameRankingItem::BossRumbleRecord::Read` | - |

Vftable symbol(s): `??_7BossRumbleRecord@GameRankingItem@@6B@`, `??_7BossRumbleRecord@GameRanking@@6B@`

## GameRankingItem::DarkStream

**class** · size 0x50 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddee70` · source `src/ms2/client/ms2/gamerankingcli.h:67` · status full

RTTI `DarkStream` · TD `0x143a6d6e0` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `int` | `m_3c` |  |
| - | `int` | `m_40` |  |
| +0x48 | `__int64` | `m_time` |  |

### Vftable `0x142ddee70` · subobject +0x0 · 2 slots

COL `0x1432601f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45ab0` | `DarkStream::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b32310` | `GameRankingItem::DarkStream::Read` | - |

Vftable symbol(s): `??_7DarkStream@GameRankingItem@@6B@`, `??_7DarkStream@GameRanking@@6B@`

## GameRankingItem::GuildPvp

**class** · size 0x50 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddeea0` · source `src/ms2/client/ms2/gamerankingcli.h:98` · status full

RTTI `GuildPvp` · TD `0x143a6d748` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `CStringW` | `m_38` |  |
| - | `int` | `m_40` |  |
| - | `int` | `m_44` |  |
| - | `int` | `m_48` |  |

### Vftable `0x142ddeea0` · subobject +0x0 · 2 slots

COL `0x143260300` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45b30` | `GuildPvp::GameRankingItem::~GameRankingItem` | - |
| 1 | `0x140b32810` | `GameRankingItem::GuildPvp::Read` | - |

Vftable symbol(s): `??_7GuildPvp@GameRankingItem@@6B@`, `??_7GuildPvp@GameRanking@@6B@`

## GameRankingItem::GuildTrophy

**class** · size 0x50 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddee40` · source `src/ms2/client/ms2/gamerankingcli.h:38` · status full

RTTI `GuildTrophy` · TD `0x143a6d670` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_rank` |  |
| +0x20 | `__int64` | `m_id` |  |
| +0x28 | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `CStringW` | `m_38` |  |
| - | `int` | `m_40` |  |
| +0x44 | `int` | `m_values[3]` |  |

### Vftable `0x142ddee40` · subobject +0x0 · 2 slots

COL `0x1432600e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45bb0` | `GuildTrophy::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b31cf0` | `GameRankingItem::GuildTrophy::Read` | - |

Vftable symbol(s): `??_7GuildTrophy@GameRankingItem@@6B@`, `??_7GuildTrophy@GameRanking@@6B@`

## GameRankingItem::IRankItem

**class** · size 0x18 (pin) · bases `CPtred` (source) · namespace `GameRankingItem` · vftable `0x142ddee28` · source `src/ms2/client/ms2/gamerankingcli.h:31` · status partial

RTTI `IRankItem` · TD `0x143a6d640` · 1 RTTI vftables, 2 slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `Read` | - | `virtual void Read(CByteBuffer& s) = 0` |

### Vftable `0x142ddee28` · subobject +0x0 · 2 slots

COL `0x143260060` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45bf0` | `IRankItem::GameRankingItem::~GameRankingItem` | - |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7IRankItem@GameRankingItem@@6B@`

## GameRankingItem::Survival

**class** · size 0x78 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddefa0` · source `src/ms2/client/ms2/gamerankingcli.h:280` · status full

RTTI `Survival` · TD `0x143a6d9b0` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `__int64` | `m_40` |  |
| - | `int` | `m_48` |  |
| - | `int` | `m_4c` |  |
| - | `int` | `m_50` |  |
| - | `int` | `m_54` |  |
| - | `int` | `m_58` |  |
| - | `__int64` | `m_60` |  |
| +0x68 | `__int64` | `m_time` |  |
| - | `int` | `m_70` |  |

### Vftable `0x142ddefa0` · subobject +0x0 · 2 slots

COL `0x1432608d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45d30` | `Survival::GameRankingItem::~GameRankingItem` | - |
| 1 | `0x140b34d70` | `GameRankingItem::Survival::Read` | - |

Vftable symbol(s): `??_7Survival@GameRankingItem@@6B@`

## GameRankingItem::UgcMapCommendation

**class** · size 0x50 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddeeb8` · source `src/ms2/client/ms2/gamerankingcli.h:114` · status full

RTTI `UgcMapCommendation` · TD `0x143a6d778` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `int` | `m_3c` |  |
| - | `__int64` | `m_40` |  |
| - | `CStringW` | `m_48` |  |

### Vftable `0x142ddeeb8` · subobject +0x0 · 2 slots

COL `0x143260388` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45db0` | `UgcMapCommendation::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b32ad0` | `GameRankingItem::UgcMapCommendation::Read` | - |

Vftable symbol(s): `??_7UgcMapCommendation@GameRankingItem@@6B@`, `??_7UgcMapCommendation@GameRanking@@6B@`

## GameRankingItem::UserPvp

**class** · size 0x48 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddee88` · source `src/ms2/client/ms2/gamerankingcli.h:83` · status full

RTTI `UserPvp` · TD `0x143a6d718` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `int` | `m_3c` |  |
| - | `int` | `m_40` |  |

### Vftable `0x142ddee88` · subobject +0x0 · 2 slots

COL `0x143260278` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45e30` | `UserPvp::GameRankingItem::~GameRankingItem` | - |
| 1 | `0x140b325a0` | `GameRankingItem::UserPvp::Read` | - |

Vftable symbol(s): `??_7UserPvp@GameRankingItem@@6B@`, `??_7UserPvp@GameRanking@@6B@`

## GameRankingItem::UserTrophy

**class** · size 0x48 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddee58` · source `src/ms2/client/ms2/gamerankingcli.h:53` · status full

RTTI `UserTrophy` · TD `0x143a6d6a8` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| +0x3c | `int` | `m_values[3]` |  |

### Vftable `0x142ddee58` · subobject +0x0 · 2 slots

COL `0x143260168` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45eb0` | `UserTrophy::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b32030` | `GameRankingItem::UserTrophy::Read` | - |

Vftable symbol(s): `??_7UserTrophy@GameRankingItem@@6B@`, `??_7UserTrophy@GameRanking@@6B@`

## GameRankingItem::WorldChampion

**class** · size 0x68 (pin) · bases `IRankItem` (source) · namespace `GameRankingItem` · vftable `0x142ddefb8` · source `src/ms2/client/ms2/gamerankingcli.h:302` · status full

RTTI `WorldChampion` · TD `0x143a6d9e0` · 1 RTTI vftables, 2 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GameRankingItem::`<br>`IRankItem` | 0 | -1 | 0 | 1 | 64 | - |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_rank` |  |
| - | `__int64` | `m_id` |  |
| - | `CStringW` | `m_name` |  |
| - | `CStringW` | `m_30` |  |
| - | `int` | `m_38` |  |
| - | `__int64` | `m_40` |  |
| - | `__int64` | `m_48` |  |
| - | `__int64` | `m_50` |  |
| - | `__int64` | `m_58` |  |
| - | `int` | `m_60` |  |

### Vftable `0x142ddefb8` · subobject +0x0 · 2 slots

COL `0x143260958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b45f30` | `WorldChampion::GameRankingItem::`<br>`~GameRankingItem` | - |
| 1 | `0x140b35140` | `GameRankingItem::WorldChampion::Read` | - |

Vftable symbol(s): `??_7WorldChampion@GameRankingItem@@6B@`, `??_7WorldChampion@GameRanking@@6B@`

## GameRankingTabData

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142e49788` · source `src/ms2/client/ms2/uigamerankingdialog.h:52` · status full

RTTI `GameRankingTabData` · TD `0x143a79dc8` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strLabel` |  |
| +0x20 | `CStringW` | `m_strTooltip` |  |
| +0x28 | `int` | `m_nSeasonID` |  |

### Vftable `0x142e49788` · subobject +0x0 · 1 slots

COL `0x1432776e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140e370e0` | `GameRankingTabData::~GameRankingTabData` | - |

Vftable symbol(s): `??_7GameRankingTabData@@6B@`

## GatheringAction

**class** · size 0x48 (pin) · bases `InteractAction` (source) · vftable `0x142db0958` · source `src/ms2/client/ms2/actionkeyobject.h:390` · status full

RTTI `GatheringAction` · TD `0x143a68558` · 1 RTTI vftables, 14 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `InteractAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ATL::CAtlArray<MS2Ptr<`<br>`CInteractGatheringObject> >` | `m_objects` |  |

### Vftable `0x142db0958` · subobject +0x0 · 14 slots

COL `0x143253738` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966100` | `GatheringAction::~GatheringAction` | - |
| 1 | `0x14095d0e0` | `GatheringAction::vfunc_1` | - |
| 2 | `0x14095d460` | `GatheringAction::vfunc_2` | - |
| 3 | `0x140958cb0` | `InteractAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095d480` | `GatheringAction::vfunc_5` | - |
| 6 | `0x14095d4a0` | `GatheringAction::vfunc_6` | - |
| 7 | `0x140958c50` | `InteractAction::vfunc_7` | - |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140958d50` | `InteractAction::vfunc_12` | - |
| 13 | `0x14095d760` | `GatheringAction::vfunc_13` | - |

Vftable symbol(s): `??_7GatheringAction@@6B@`

## GaussianBlurEffect

**class** · size 0x58 (pin) · bases `CScreenEffectBase` (source) · vftable `0x142e24658` · source `src/ms2/client/ms2/gaussianblureffectparam.h:21` · status partial

RTTI `GaussianBlurEffect` · TD `0x143a754d0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CScreenEffectBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `float` | `m_fOffsetMin` |  |
| +0x54 | `float` | `m_fOffsetMax` | = 1 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140cfd410` | `virtual void vfunc_1()` |
| 4 | own | `vfunc_4` | `0x140cfd450` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x140cfd6e0` | `virtual int vfunc_5()` |
| 7 | own | `vfunc_7` | `0x140cfd490` | `virtual void vfunc_7(int nState,`<br>`float fAlpha)` |

### Vftable `0x142e24658` · subobject +0x0 · 8 slots

COL `0x14326ea50` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cfd660` | `GaussianBlurEffect::~GaussianBlurEffect` | - |
| 1 | `0x140cfd410` | `GaussianBlurEffect::vfunc_1` | yes |
| 2 | `0x140dbd710` | `CScreenEffectBase::vfunc_2` | yes |
| 3 | `0x140dbd9c0` | `CScreenEffectBase::vfunc_3` | yes |
| 4 | `0x140cfd450` | `GaussianBlurEffect::vfunc_4` | yes |
| 5 | `0x140cfd6e0` | `GaussianBlurEffect::vfunc_5` | yes |
| 6 | `0x140dbdab0` | `CScreenEffectBase::vfunc_6` | yes |
| 7 | `0x140cfd490` | `GaussianBlurEffect::vfunc_7` | yes |

Vftable symbol(s): `??_7GaussianBlurEffect@@6B@`

## GaussianBlurEffectParam

**class** · size 0x68 (pin) · bases `CPostEffectParam` (source) · vftable `0x142e24610` · source `src/ms2/client/ms2/gaussianblureffectparam.h:8` · status partial

RTTI `GaussianBlurEffectParam` · TD `0x143a754a0` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPostEffectParam` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x60 | `float` | `m_fOffsetMin` | "offsetMin" |
| +0x64 | `float` | `m_fOffsetMax` | "offsetMax" = 1 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140cfd300` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |

### Vftable `0x142e24610` · subobject +0x0 · 8 slots

COL `0x14326e9c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cfd6a0` | `GaussianBlurEffectParam::`<br>`~GaussianBlurEffectParam` | - |
| 1 | `0x140cfd300` | `GaussianBlurEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x140dbce60` | `CPostEffectParam::vfunc_6` | yes |
| 7 | `0x140dbcf00` | `CPostEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7GaussianBlurEffectParam@@6B@`

## GaussianBlurRenderStep

**class** · size 0xa8 (scan) · bases `PostProcessEffect` (source) · vftable `0x142f50160` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:294` · status partial

RTTI `GaussianBlurRenderStep` · TD `0x143a93048` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PostProcessEffect` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0xa0 | `efd::SmartPointer<NiRenderedTexture>` | `m_a0` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GaussianBlurRenderStep` | `0x1416a1450` | `virtual`<br>`~GaussianBlurRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416a1960` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416a1980` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416a1970` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416a1490` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |
| 16 | own | `vfunc_16` | `0x1416a1870` | `virtual void vfunc_16(`<br>`)` |
| 22 | own | `vfunc_22` | `0x1416a18b0` | `virtual void vfunc_22(`<br>`)` |

### Vftable `0x142f50160` · subobject +0x0 · 23 slots

COL `0x1432af478` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a1900` | `GaussianBlurRenderStep::`<br>`~GaussianBlurRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a1960` | `GaussianBlurRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x1416a1980` | `GaussianBlurRenderStep::vfunc_13` | yes |
| 14 | `0x1416a1970` | `GaussianBlurRenderStep::vfunc_14` | yes |
| 15 | `0x1416a1490` | `GaussianBlurRenderStep::vfunc_15` | yes |
| 16 | `0x1416a1870` | `GaussianBlurRenderStep::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x1416a18b0` | `GaussianBlurRenderStep::vfunc_22` | yes |

Vftable symbol(s): `??_7GaussianBlurRenderStep@@6B@`

## GemSlot

**class** · size 0xa8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142ecd568` (base subobject) · source `src/ms2/client/ms2/gemslot.h:18` · status full

RTTI `GemSlot` · TD `0x143a851e8` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `MS2Ptr<PCInfo>` | `m_spPC` |  |
| +0xa0 | `int` | `m_nGemType` |  |
| - | `int` | `m_pad_a4` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14126d9b0` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~GemSlot` | `0x14126e140` | `virtual ~GemSlot() = default` |
| 8 | own | `vfunc_8` | `0x14126dd30` | `virtual int vfunc_8(void* p)` |
| 9 | own | `vfunc_9` | `0x14126e080` | `virtual void vfunc_9()` |
| 14 | own | `vfunc_14` | `0x14126d430` | `virtual int vfunc_14()` |
| 17 | own | `vfunc_17` | `0x14126d210` | `virtual int vfunc_17()` |
| 18 | own | `vfunc_18` | `0x14126d240` | `virtual int vfunc_18(void* p)` |
| 20 | own | `vfunc_20` | `0x14126d500` | `virtual int vfunc_20()` |
| 21 | own | `vfunc_21` | `0x14126d670` | `virtual int vfunc_21()` |
| 25 | own | `vfunc_25` | `0x14126d7e0` | `virtual MS2Ptr<CItem> vfunc_25(`<br>`)` |

### Vftable `0x142ecd568` · subobject +0x0 · 26 slots

COL `0x14328e1b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14126e180` | `GemSlot::~GemSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14126e1e0` | `GemSlot::GetClassDesc` | - |
| 3 | `0x14126e250` | `GemSlot::TypeCast` | - |
| 4 | `0x14126e2a0` | `GemSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x14126dd30` | `GemSlot::vfunc_8` | yes |
| 9 | `0x14126e080` | `GemSlot::vfunc_9` | yes |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x14126d430` | `GemSlot::vfunc_14` | yes |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x14126d210` | `GemSlot::vfunc_17` | yes |
| 18 | `0x14126d240` | `GemSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x14126d500` | `GemSlot::vfunc_20` | yes |
| 21 | `0x14126d670` | `GemSlot::vfunc_21` | yes |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x14126d7e0` | `GemSlot::vfunc_25` | yes |

### Vftable `0x142ecd640` · subobject +0x78 · 1 slots

COL `0x14328e260` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14126d9b0` | `GemSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7GemSlot@@6BBindData@NotifyContext@@@`, `??_7GemSlot@@6BITooltip@@@`

## GemSlotBag

**class** · size 0xe0 (pin) · bases `DragSlotBag` (source) · vftable `0x142ecd7f8` · source `src/ms2/client/ms2/gemslot.h:53` · status full

RTTI `GemSlotBag` · TD `0x143a85208` · 1 RTTI vftables, 17 slots · 16 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `MS2Ptr<PCInfo>` | `m_spPC` |  |
| +0x98 | `ATL::CAtlMap<int, GemType>` | `m_mapSlot` | slot index -> gem type |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GemSlotBag` | `0x14126e6f0` | `virtual ~GemSlotBag()` |
| 15 | own | `vfunc_15` | `0x14126e750` | `virtual CString vfunc_15(int`<br>`nIndex)` |
| 16 | own | `vfunc_16` | `0x14126e810` | `virtual DragSlot* vfunc_16(`<br>`int nIndex)` |

### Vftable `0x142ecd7f8` · subobject +0x0 · 17 slots

COL `0x14328e288` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14126eb70` | `GemSlotBag::~GemSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14126edd0` | `GemSlotBag::GetClassDesc` | - |
| 3 | `0x14126fa40` | `GemSlotBag::TypeCast` | - |
| 4 | `0x14126fa90` | `GemSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x14126e750` | `GemSlotBag::vfunc_15` | yes |
| 16 | `0x14126e810` | `GemSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7GemSlotBag@@6B@`

## GemStoneSlot

**class** · size 0xf8 (pin) · bases `ItemInfoSlot` (source) · vftable `0x142e249d0` (base subobject) · source `src/ms2/client/ms2/gemstoneslot.h:19` · status full

RTTI `GemStoneSlot` · TD `0x143a75590` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemInfoSlot` | 0 | -1 | 0 | 6 | 64 | yes |
| 2 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | - |
| 3 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 4 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 7 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xe8 | `MS2Ptr<CGemStoneItem>` | `m_spGem` | socket record (equipment,<br>gemstone, locked) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 8 | own | `vfunc_8` | `0x140cfda30` | `virtual int vfunc_8(void* p)` |
| 18 | own | `vfunc_18` | `0x140cfdbe0` | `virtual int vfunc_18(void* p)` |

### Vftable `0x142e249d0` · subobject +0x0 · 26 slots

COL `0x14326ead8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cfe970` | `GemStoneSlot::~GemStoneSlot` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140cfea70` | `GemStoneSlot::GetClassDesc` | - |
| 3 | `0x140cfec00` | `GemStoneSlot::TypeCast` | - |
| 4 | `0x140cfec50` | `GemStoneSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140cfda30` | `GemStoneSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x141415c20` | `ItemInfoSlot::vfunc_11` | yes |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x1422cc530` | `DragSlot::vfunc_14` | - |
| 15 | `0x141415a70` | `ItemInfoSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x140cfdbe0` | `GemStoneSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x141415b60` | `ItemInfoSlot::vfunc_25` | yes |

### Vftable `0x142e24aa8` · subobject +0x78 · 1 slots

COL `0x14326ec10` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141415c90` | `ItemInfoSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7GemStoneSlot@@6BBindData@NotifyContext@@@`, `??_7GemStoneSlot@@6BITooltip@@@`

## GemStoneSlotBag

**class** · size 0xa0 (pin) · bases `DragSlotBag` (source) · vftable `0x142e24ac8` · source `src/ms2/client/ms2/gemstoneslot.h:46` · status full

RTTI `GemStoneSlotBag` · TD `0x143a755e0` · 1 RTTI vftables, 17 slots · 17 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `GetGemFn` | `m_pfnGetGem` |  |
| +0x90 | `void*` | `m_pSockets` | the socket record array handed to the<br>callback |
| +0x98 | `int` | `m_nIconType` |  |
| +0x9c | `int` | `m_nFlags` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GemStoneSlotBag` | `0x140cfe290` | `virtual ~GemStoneSlotBag(`<br>`)` |
| 16 | own | `vfunc_16` | `0x140cfe2c0` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)` |

### Vftable `0x142e24ac8` · subobject +0x0 · 17 slots

COL `0x14326ec38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cfe9d0` | `GemStoneSlotBag::~GemStoneSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140cfea80` | `GemStoneSlotBag::GetClassDesc` | - |
| 3 | `0x140cfeca0` | `GemStoneSlotBag::TypeCast` | - |
| 4 | `0x140cfecf0` | `GemStoneSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x1422cd120` | `DragSlotBag::vfunc_15` | - |
| 16 | `0x140cfe2c0` | `GemStoneSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7GemStoneSlotBag@@6B@`

## GfxImageLoaderParam

**class** · size 0x30 (pin) · bases `ImageLoaderParam` (source) · vftable `0x142dc9c30` · source `src/ms2/client/ms2/asyncimageloader.cpp:80` · status partial

RTTI `GfxImageLoaderParam` · TD `0x143a6ae68` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ImageLoaderParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `Unk_GfxRef` | `m_28` | the Scaleform image that shows the texture |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GfxImageLoaderParam` | - | `virtual`<br>`~GfxImageLoaderParam()` |

### Vftable `0x142dc9c30` · subobject +0x0 · 2 slots

COL `0x14325a2b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5ae70` | `GfxImageLoaderParam::~GfxImageLoaderParam` | yes |
| 1 | `0x140a5af90` | `GfxImageLoaderParam::vfunc_1` | - |

Vftable symbol(s): `??_7GfxImageLoaderParam@@6B@`

## GFxLogger

**class** · size 0x10 (scan) · bases `Scaleform::Log`, `Scaleform::RefCountBase<class Scaleform::Log, 2>`, `Scaleform::RefCountBaseStatImpl<class Scaleform::RefCountImpl, 2>`, `Scaleform::RefCountImpl`, `Scaleform::RefCountImplCore` (RTTI) · vftable `0x142dc9da0` · source `src/ms2/client/ms2/uiservice.cpp:369` · status partial

RTTI `GFxLogger` · TD `0x143a6afd8` · 1 RTTI vftables, 2 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `Scaleform::Log` | 0 | -1 | 0 | 4 | 64 | - |
| 2 | `Scaleform::`<br>`RefCountBase<class`<br>`Scaleform::Log, 2>` | 0 | -1 | 0 | 3 | 64 | - |
| 3 | `Scaleform::`<br>`RefCountBaseStatImpl<`<br>`class Scaleform::`<br>`RefCountImpl, 2>` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `Scaleform::`<br>`RefCountImpl` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `Scaleform::`<br>`RefCountImplCore` | 0 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxLogger` | - | `virtual ~GFxLogger()` |

### Vftable `0x142dc9da0` · subobject +0x0 · 2 slots

COL `0x14325a5e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5c3c0` | `GFxLogger::~GFxLogger` | yes |
| 1 | `0x140a5bbc0` | `GFxLogger::LogMessageVarg` | - |

Vftable symbol(s): `??_7GFxLogger@@6B@`

## GFxMovieBackground

**class** · size 0xe8 (pin) · bases `GFxMovieEventHandler` (source) · vftable `0x142ecf538` · source `src/ms2/client/ms2/gfxmoviebackground.h:51` · status partial

RTTI `GFxMovieBackground` · TD `0x143a852c0` · 1 RTTI vftables, 40 slots · flags: offsets-incomplete, rtti-vftables

> // gfxmoviebackground.h - GFxMovieBackground (RTTI .?AVGFxMovieBackground@@, 0xe8 bytes, base GFxMovieEventHandler): the Scaleform

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GFxMovieEventHandler` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GFxMovie` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x90 | `unsigned` | `m_nCameraFlag` | push<br>"setCameraDistance" |
| +0x94 | `unsigned` | `m_nPosFlag` | push "updatePos" |
| +0x98 | `unsigned` | `m_n98` | minimap viewport id |
| - | `unsigned` | `m_pad_9c` |  |
| +0xa0 | `CString` | `m_strBg` | background file name |
| +0xa8 | `int` | `m_bLoaded` | "loadComplete" received |
| - | `int` | `m_pad_ac` |  |
| +0xb0 | `efd::SmartPointer<`<br>`MinimapViewport>` | `m_spViewport` |  |
| +0xb8 | `MS2Ptr<AScript>` | `m_spScript` | the AS object of the<br>background clip |
| +0xc8 | `efd::SmartPointer<`<br>`NiRenderedTexture>` | `m_spRenderTexture` |  |
| +0xd0 | `Unk_BgOverlay*` | `m_pOverlay` |  |
| +0xd8 | `efd::SmartPointer<`<br>`NiScreenFillingRenderView>` | `m_spRenderView` |  |
| +0xe0 | `Unk_BgComPtr<`<br>`Unk_BgTarget>` | `m_spRenderTarget` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxMovieBackground` | `0x141279840` | `virtual`<br>`~GFxMovieBackground()` |
| 2 | own | `vfunc_2` | `0x14127cc60` | `virtual void* vfunc_2(`<br>`)` |
| 4 | own | `vfunc_4` | `0x141279a70` | `virtual void vfunc_4(`<br>`void* pUnused, const`<br>`char* szEvent, const`<br>`Scaleform::GFx::`<br>`Value* pArgs, unsigned`<br>`nArgs)` |
| 5 | own | `vfunc_5` | `0x141279de0` | `virtual void vfunc_5(`<br>`bool b)` |
| 6 | own | `vfunc_6` | `0x141279df0` | `virtual int vfunc_6(`<br>`MS2_GFX_LOADER*`<br>`pLoader, CString`<br>`strPath, int`<br>`nLoadFlags)` |
| 7 | own | `vfunc_7` | `0x141279f90` | `virtual int vfunc_7(`<br>`int x, int y)` |
| 8 | own | `vfunc_8` | `0x14127a070` | `virtual void vfunc_8(`<br>`float fTime)` |
| 9 | own | `vfunc_9` | `0x14127a3a0` | `virtual void vfunc_9(`<br>`MS2_GFX_PTR(`<br>`Unk_GFxHandleObj)`<br>`spObj, MS2_GFX_PTR(`<br>`Unk_GFxUIRenderer2D)`<br>`spHandle)` |
| 11 | own | `vfunc_11` | `0x14127a580` | `virtual void vfunc_11(`<br>`)` |
| 12 | own | `vfunc_12` | `0x14127a6c0` | `virtual void vfunc_12(`<br>`)` |
| 13 | own | `vfunc_13` | `0x14127a7e0` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x14127a8a0` | `virtual int vfunc_14(`<br>`void* hwnd, unsigned`<br>`msg, unsigned __int64`<br>`wParam, __int64`<br>`lParam)` |
| 16 | own | `vfunc_16` | `0x14127afd0` | `virtual void vfunc_16(`<br>`)` |
| 39 | own | `vfunc_39` | `0x14127b040` | `virtual void vfunc_39(`<br>`int a, int b, int c,`<br>`bool d, bool e)` |

### Vftable `0x142ecf538` · subobject +0x0 · 40 slots

COL `0x14328e420` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14127c9d0` | `GFxMovieBackground::~GFxMovieBackground` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14127cc60` | `GFxMovieBackground::vfunc_2` | yes |
| 3 | `0x1422bd350` | `GFxMovie::vfunc_3` | yes |
| 4 | `0x141279a70` | `GFxMovieBackground::vfunc_4` | yes |
| 5 | `0x141279de0` | `GFxMovieBackground::vfunc_5` | yes |
| 6 | `0x141279df0` | `GFxMovieBackground::vfunc_6` | yes |
| 7 | `0x141279f90` | `GFxMovieBackground::vfunc_7` | yes |
| 8 | `0x14127a070` | `GFxMovieBackground::vfunc_8` | yes |
| 9 | `0x14127a3a0` | `GFxMovieBackground::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x14127a580` | `GFxMovieBackground::vfunc_11` | yes |
| 12 | `0x14127a6c0` | `GFxMovieBackground::vfunc_12` | yes |
| 13 | `0x14127a7e0` | `GFxMovieBackground::vfunc_13` | yes |
| 14 | `0x14127a8a0` | `GFxMovieBackground::vfunc_14` | yes |
| 15 | `0x1422d9c30` | `GFxMovieEventHandler::vfunc_15` | yes |
| 16 | `0x14127afd0` | `GFxMovieBackground::vfunc_16` | yes |
| 17 | `0x1422d9e60` | `GFxMovieEventHandler::vfunc_17` | yes |
| 18 | `0x1422d9ef0` | `GFxMovieEventHandler::vfunc_18` | yes |
| 19 | `0x1422d9f90` | `GFxMovieEventHandler::vfunc_19` | yes |
| 20 | `0x1422d9fb0` | `GFxMovieEventHandler::vfunc_20` | yes |
| 21 | `0x1422d9fd0` | `GFxMovieEventHandler::vfunc_21` | yes |
| 22 | `0x1422da020` | `GFxMovieEventHandler::vfunc_22` | yes |
| 23 | `0x1422da060` | `GFxMovieEventHandler::vfunc_23` | yes |
| 24 | `0x1422da0a0` | `GFxMovieEventHandler::vfunc_24` | yes |
| 25 | `0x1422da150` | `GFxMovieEventHandler::vfunc_25` | yes |
| 26 | `0x1422da1e0` | `GFxMovieEventHandler::vfunc_26` | yes |
| 27 | `0x1422da2e0` | `GFxMovieEventHandler::vfunc_27` | yes |
| 28 | `0x1422da300` | `GFxMovieEventHandler::vfunc_28` | yes |
| 29 | `0x1422da340` | `GFxMovieEventHandler::vfunc_29` | yes |
| 30 | `0x1422da360` | `GFxMovieEventHandler::vfunc_30` | yes |
| 31 | `0x1422da420` | `GFxMovieEventHandler::vfunc_31` | yes |
| 32 | `0x1422da4e0` | `GFxMovieEventHandler::vfunc_32` | yes |
| 33 | `0x1422da5a0` | `GFxMovieEventHandler::vfunc_33` | yes |
| 34 | `0x1422da660` | `GFxMovieEventHandler::vfunc_34` | yes |
| 35 | `0x1422da720` | `GFxMovieEventHandler::vfunc_35` | yes |
| 36 | `0x1422da7e0` | `GFxMovieEventHandler::vfunc_36` | yes |
| 37 | `0x1422da8a0` | `GFxMovieEventHandler::vfunc_37` | yes |
| 38 | `0x1422da960` | `GFxMovieEventHandler::vfunc_38` | yes |
| 39 | `0x14127b040` | `GFxMovieBackground::vfunc_39` | yes |

Vftable symbol(s): `??_7GFxMovieBackground@@6B@`

## GFxMovieDamage

**class** · size 0x138 (pin) · bases `GFxMovieEventHandler` (source) · vftable `0x142ddf890` · source `src/ms2/client/ms2/gfxmoviedamage.h:17` · status partial

RTTI `GFxMovieDamage` · TD `0x143a6dee8` · 1 RTTI vftables, 40 slots · flags: offsets-incomplete, rtti-vftables

> // gfxmoviedamage.h - GFxMovieDamage (RTTI .?AVGFxMovieDamage@@, 0x138 bytes, base GFxMovieEventHandler): the GFx movie of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GFxMovieEventHandler` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GFxMovie` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` | ("GFxMovieDamage", parent<br>GFxMovieEventHandler) |
| +0x90 | `FontMap` | `m_90` | the loaded fonts by font id |
| +0xd8 | `FontMap` | `m_d8` | the queued fonts |
| +0x120 | `CString` | `m_120` | the name of a movie that is not a<br>font (never set here) |
| +0x128 | `MS2Ptr<UIDamageText>` | `m_128` | the damage-number HUD |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxMovieDamage` | `0x140b610f0` | `virtual ~GFxMovieDamage(`<br>`)` |
| 4 | own | `vfunc_4` | `0x140b61200` | `virtual void vfunc_4(`<br>`void* pMovie, const char*`<br>`szEvent, const Scaleform::`<br>`GFx::Value* pArgs, unsigned`<br>`nArgs)` |
| 8 | own | `vfunc_8` | `0x140b617f0` | `virtual void vfunc_8(`<br>`float fTime)` |
| 11 | own | `vfunc_11` | `0x140b61190` | `virtual void vfunc_11()` |
| 14 | own | `vfunc_14` | `0x140b617d0` | `virtual int vfunc_14(`<br>`void* hwnd, unsigned msg,`<br>`unsigned __int64 wParam,`<br>`__int64 lParam)` |

### Vftable `0x142ddf890` · subobject +0x0 · 40 slots

COL `0x143261578` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b62e40` | `GFxMovieDamage::~GFxMovieDamage` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140b634b0` | `GFxMovieDamage::vfunc_2` | - |
| 3 | `0x1422bd350` | `GFxMovie::vfunc_3` | yes |
| 4 | `0x140b61200` | `GFxMovieDamage::vfunc_4` | yes |
| 5 | `0x1422bd390` | `GFxMovie::vfunc_5` | yes |
| 6 | `0x1422bd3f0` | `GFxMovie::vfunc_6` | yes |
| 7 | `0x1422bd880` | `GFxMovie::vfunc_7` | yes |
| 8 | `0x140b617f0` | `GFxMovieDamage::vfunc_8` | yes |
| 9 | `0x1422bdb90` | `GFxMovie::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x140b61190` | `GFxMovieDamage::vfunc_11` | yes |
| 12 | `0x1422bddd0` | `GFxMovie::vfunc_12` | yes |
| 13 | `0x1422bdde0` | `GFxMovie::vfunc_13` | yes |
| 14 | `0x140b617d0` | `GFxMovieDamage::vfunc_14` | yes |
| 15 | `0x1422d9c30` | `GFxMovieEventHandler::vfunc_15` | yes |
| 16 | `0x1422d9db0` | `GFxMovieEventHandler::vfunc_16` | yes |
| 17 | `0x1422d9e60` | `GFxMovieEventHandler::vfunc_17` | yes |
| 18 | `0x1422d9ef0` | `GFxMovieEventHandler::vfunc_18` | yes |
| 19 | `0x1422d9f90` | `GFxMovieEventHandler::vfunc_19` | yes |
| 20 | `0x1422d9fb0` | `GFxMovieEventHandler::vfunc_20` | yes |
| 21 | `0x1422d9fd0` | `GFxMovieEventHandler::vfunc_21` | yes |
| 22 | `0x1422da020` | `GFxMovieEventHandler::vfunc_22` | yes |
| 23 | `0x1422da060` | `GFxMovieEventHandler::vfunc_23` | yes |
| 24 | `0x1422da0a0` | `GFxMovieEventHandler::vfunc_24` | yes |
| 25 | `0x1422da150` | `GFxMovieEventHandler::vfunc_25` | yes |
| 26 | `0x1422da1e0` | `GFxMovieEventHandler::vfunc_26` | yes |
| 27 | `0x1422da2e0` | `GFxMovieEventHandler::vfunc_27` | yes |
| 28 | `0x1422da300` | `GFxMovieEventHandler::vfunc_28` | yes |
| 29 | `0x1422da340` | `GFxMovieEventHandler::vfunc_29` | yes |
| 30 | `0x1422da360` | `GFxMovieEventHandler::vfunc_30` | yes |
| 31 | `0x1422da420` | `GFxMovieEventHandler::vfunc_31` | yes |
| 32 | `0x1422da4e0` | `GFxMovieEventHandler::vfunc_32` | yes |
| 33 | `0x1422da5a0` | `GFxMovieEventHandler::vfunc_33` | yes |
| 34 | `0x1422da660` | `GFxMovieEventHandler::vfunc_34` | yes |
| 35 | `0x1422da720` | `GFxMovieEventHandler::vfunc_35` | yes |
| 36 | `0x1422da7e0` | `GFxMovieEventHandler::vfunc_36` | yes |
| 37 | `0x1422da8a0` | `GFxMovieEventHandler::vfunc_37` | yes |
| 38 | `0x1422da960` | `GFxMovieEventHandler::vfunc_38` | yes |
| 39 | `0x1422daa40` | `GFxMovieEventHandler::vfunc_39` | yes |

Vftable symbol(s): `??_7GFxMovieDamage@@6B@`

## GFxMovieUgc

**class** · size 0xc0 (pin) · bases `GFxMovieEventHandler` (source) · vftable `0x142ecf758` · source `src/ms2/client/ms2/gfxmovieugc.h:17` · status partial

RTTI `GFxMovieUgc` · TD `0x143a852f0` · 1 RTTI vftables, 42 slots · flags: offsets-incomplete, rtti-vftables

> // gfxmovieugc.h - GFxMovieUgc (RTTI .?AVGFxMovieUgc@@, 0xc0 bytes, base GFxMovieEventHandler): a Scaleform movie drawn into

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `GFxMovieEventHandler` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `GFxMovie` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` | ("GFxMovieUgc", parent<br>GFxMovieEventHandler) |
| +0x90 | `CString` | `m_strName` |  |
| +0x98 | `efd::SmartPointer<`<br>`NiAVObject>` | `m_spObject` | the object that shows<br>the movie |
| +0xa0 | `MS2Ptr<ASUIComponent>` | `m_spComponent` | (only reset here) |
| +0xb0 | `efd::SmartPointer<`<br>`NiRenderedTexture>` | `m_spRenderTexture` |  |
| +0xb8 | `Unk_BgComPtr<`<br>`Unk_BgTarget>` | `m_spRenderTarget` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GFxMovieUgc` | `0x14127d360` | `virtual ~GFxMovieUgc()` |
| 2 | own | `vfunc_2` | `0x14127e060` | `virtual void* vfunc_2()` |
| 4 | own | `vfunc_4` | `0x14127d4b0` | `virtual void vfunc_4(void*`<br>`pUnused, const char* szEvent,`<br>`const Scaleform::GFx::Value*`<br>`pArgs, unsigned nArgs)` |
| 6 | own | `vfunc_6` | `0x14127d4d0` | `virtual int vfunc_6(`<br>`MS2_GFX_LOADER* pLoader,`<br>`CString strPath, int`<br>`nLoadFlags)` |
| 7 | own | `vfunc_7` | `0x14127d640` | `virtual int vfunc_7(int x,`<br>`int y)` |
| 9 | own | `vfunc_9` | `0x14127d720` | `virtual void vfunc_9(`<br>`MS2_GFX_PTR(Unk_GFxHandleObj)`<br>`spObj, MS2_GFX_PTR(`<br>`Unk_GFxUIRenderer2D) spHandle)` |
| 11 | own | `vfunc_11` | `0x14127d900` | `virtual void vfunc_11()` |
| 12 | own | `vfunc_12` | `0x14127d9d0` | `virtual void vfunc_12()` |
| 13 | own | `vfunc_13` | `0x14127da50` | `virtual bool vfunc_13()` |
| 14 | own | `vfunc_14` | `0x14127dbc0` | `virtual int vfunc_14(void*`<br>`hwnd, unsigned msg, unsigned`<br>`__int64 wParam, __int64`<br>`lParam)` |
| 39 | own | `vfunc_39` | `0x14127dc10` | `virtual void vfunc_39(int a,`<br>`int b, int c, bool d, bool e)` |
| 40 | own | `vfunc_40` | `0x14127dad0` | `virtual void vfunc_40()` |
| 41 | own | `vfunc_41` | `0x14127db60` | `virtual void vfunc_41()` |

### Vftable `0x142ecf758` · subobject +0x0 · 42 slots

COL `0x14328e4b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14127e000` | `GFxMovieUgc::~GFxMovieUgc` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14127e060` | `GFxMovieUgc::vfunc_2` | yes |
| 3 | `0x1422bd350` | `GFxMovie::vfunc_3` | yes |
| 4 | `0x14127d4b0` | `GFxMovieUgc::vfunc_4` | yes |
| 5 | `0x1422bd390` | `GFxMovie::vfunc_5` | yes |
| 6 | `0x14127d4d0` | `GFxMovieUgc::vfunc_6` | yes |
| 7 | `0x14127d640` | `GFxMovieUgc::vfunc_7` | yes |
| 8 | `0x1422bda00` | `GFxMovie::vfunc_8` | yes |
| 9 | `0x14127d720` | `GFxMovieUgc::vfunc_9` | yes |
| 10 | `0x1422bdc50` | `GFxMovie::vfunc_10` | yes |
| 11 | `0x14127d900` | `GFxMovieUgc::vfunc_11` | yes |
| 12 | `0x14127d9d0` | `GFxMovieUgc::vfunc_12` | yes |
| 13 | `0x14127da50` | `GFxMovieUgc::vfunc_13` | yes |
| 14 | `0x14127dbc0` | `GFxMovieUgc::vfunc_14` | yes |
| 15 | `0x1422d9c30` | `GFxMovieEventHandler::vfunc_15` | yes |
| 16 | `0x1422d9db0` | `GFxMovieEventHandler::vfunc_16` | yes |
| 17 | `0x1422d9e60` | `GFxMovieEventHandler::vfunc_17` | yes |
| 18 | `0x1422d9ef0` | `GFxMovieEventHandler::vfunc_18` | yes |
| 19 | `0x1422d9f90` | `GFxMovieEventHandler::vfunc_19` | yes |
| 20 | `0x1422d9fb0` | `GFxMovieEventHandler::vfunc_20` | yes |
| 21 | `0x1422d9fd0` | `GFxMovieEventHandler::vfunc_21` | yes |
| 22 | `0x1422da020` | `GFxMovieEventHandler::vfunc_22` | yes |
| 23 | `0x1422da060` | `GFxMovieEventHandler::vfunc_23` | yes |
| 24 | `0x1422da0a0` | `GFxMovieEventHandler::vfunc_24` | yes |
| 25 | `0x1422da150` | `GFxMovieEventHandler::vfunc_25` | yes |
| 26 | `0x1422da1e0` | `GFxMovieEventHandler::vfunc_26` | yes |
| 27 | `0x1422da2e0` | `GFxMovieEventHandler::vfunc_27` | yes |
| 28 | `0x1422da300` | `GFxMovieEventHandler::vfunc_28` | yes |
| 29 | `0x1422da340` | `GFxMovieEventHandler::vfunc_29` | yes |
| 30 | `0x1422da360` | `GFxMovieEventHandler::vfunc_30` | yes |
| 31 | `0x1422da420` | `GFxMovieEventHandler::vfunc_31` | yes |
| 32 | `0x1422da4e0` | `GFxMovieEventHandler::vfunc_32` | yes |
| 33 | `0x1422da5a0` | `GFxMovieEventHandler::vfunc_33` | yes |
| 34 | `0x1422da660` | `GFxMovieEventHandler::vfunc_34` | yes |
| 35 | `0x1422da720` | `GFxMovieEventHandler::vfunc_35` | yes |
| 36 | `0x1422da7e0` | `GFxMovieEventHandler::vfunc_36` | yes |
| 37 | `0x1422da8a0` | `GFxMovieEventHandler::vfunc_37` | yes |
| 38 | `0x1422da960` | `GFxMovieEventHandler::vfunc_38` | yes |
| 39 | `0x14127dc10` | `GFxMovieUgc::vfunc_39` | yes |
| 40 | `0x14127dad0` | `GFxMovieUgc::vfunc_40` | yes |
| 41 | `0x14127db60` | `GFxMovieUgc::vfunc_41` | yes |

Vftable symbol(s): `??_7GFxMovieUgc@@6B@`

## GPUBass

**class** · size 0x8 (scan) · vftable `0x142dbf958` · source `src/ms2/client/ms2/gpumanager.h:19` · status partial

RTTI `name` · TD `0x143a69dd8` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

> // Vendor helper interface (RTTI name GPUBass; base of NvidiaGPU / ATiGPU, ?\atigpu.cpp). The no-GPU default bodies return 0.

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GPUBass` | `0x1409f0f50` | `virtual ~GPUBass()` |
| 1 | own | `vfunc_1` | - | `virtual int vfunc_1() = 0` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2() = 0` |
| 3 | own | `vfunc_3` | `0x1409f1060` | `virtual int vfunc_3(int* a, int*`<br>`b)` |
| 4 | own | `vfunc_4` | `0x1409f0ff0` | `virtual unsigned __int64 vfunc_4(`<br>`)` |
| 5 | own | `vfunc_5` | `0x1409f1020` | `virtual int vfunc_5(unsigned`<br>`__int64* a, unsigned __int64* b)` |

### Vftable `0x142dbf958` · subobject +0x0 · 6 slots

COL `0x143257498` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f0fb0` | `GPUBass::~GPUBass` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 3 | `0x1409f1060` | `GPUBass::vfunc_3` | yes |
| 4 | `0x1409f0ff0` | `GPUBass::vfunc_4` | yes |
| 5 | `0x1409f1020` | `GPUBass::vfunc_5` | yes |

Vftable symbol(s): `??_7GPUBass@@6B@`

## GPUManager

**class** · size 0x78 (pin) · bases `TSingleton<GPUManager>` (source) · vftable `0x142efb340` · source `src/ms2/client/ms2/gpumanager.h:126` · status partial

RTTI `name` · TD `0x143a88558` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // GPUManager (RTTI name): picks the vendor GPU helper (NVIDIA/AMD-ATI/Intel) from the display adapter name and polls memory use.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`GPUManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_type` | 1 nvidia, 2 amd/ati, 3 intel |
| +0x0c | `float` | `m_elapsed` |  |
| +0x10 | `GPUBass*` | `m_gpu` |  |
| +0x18 | `CStringW` | `m_name` |  |
| +0x20 | `unsigned __int64` | `m_20` |  |
| +0x28 | `unsigned __int64` | `m_28` |  |
| +0x30 | `int` | `m_30` |  |
| +0x34 | `int` | `m_34` |  |
| +0x38 | `unsigned __int64` | `m_38` |  |
| +0x40 | `Timer` | `m_timer` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~GPUManager` | `0x141375320` | `virtual ~GPUManager()` |

### Vftable `0x142efb340` · subobject +0x0 · 1 slots

COL `0x143293ff0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141375c40` | `GPUManager::~GPUManager` | yes |

Vftable symbol(s): `??_7GPUManager@@6B@`

## GroupMessengerData::TalkLog

**class** · size 0x38 (pin) · bases `CPtred` (source) · namespace `GroupMessengerData` · vftable `0x142f18da0` · source `src/ms2/client/ms2/messengerdata.h:169` · status partial

RTTI `TalkLog` · TD `0x143a8b7d0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `CStringW` | `m_strMsg` |  |
| +0x28 | `int` | `m_nKind` |  |
| +0x2c | `int` | `m_nA` |  |
| +0x30 | `int` | `m_nB` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TalkLog` | `0x141484580` | `virtual ~TalkLog() = default` |

### Vftable `0x142f18dd0` · subobject +0x0 · 1 slots

COL `0x14329bf48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141484660` | `TalkLog::GroupMessengerData::`<br>`~GroupMessengerData` | - |

Vftable symbol(s): `??_7TalkLog@MessengerData@@6B@`, `??_7TalkLog@GroupMessengerData@@6B@`

## GroupMessengerData::TalkLogList

**class** · size 0x60 (pin) · bases `CPtred` (source) · namespace `GroupMessengerData` · vftable `0x142fa9fc8` · source `src/ms2/client/ms2/uigroupmessenger.h:34` · status partial

RTTI `TalkLogList` · TD `0x143a99828` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `ATL::CAtlArray<TalkLog>` | `m_logs` |  |
| +0x38 | `std::deque<CStringW>` | `m_lines` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TalkLogList` | `0x141955170` | `virtual ~TalkLogList() =`<br>`default` |

### Vftable `0x142fa9fc8` · subobject +0x0 · 1 slots

COL `0x1432c0ce8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419556d0` | `TalkLogList::GroupMessengerData::`<br>`~GroupMessengerData` | - |

Vftable symbol(s): `??_7TalkLogList@GroupMessengerData@@6B@`

## HardwareInstancingService

**class** · size 0xb0 (pin) · bases `efd::ISystemService`, `egf::IPropertyCallback`, `IWorldServiceCallback` (source) · vftable `0x142f0c198` (base subobject) · source `src/ms2/client/ms2/hardwareinstancingservice.h:112` · status partial

RTTI `name` · TD `0x143a8a060` · 3 RTTI vftables, 26 slots · flags: vtable-base-only, rtti-vftables

> // HardwareInstancingService (RTTI name): efd system service (class id 0x06100009) that draws the static instanced

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `efd::ISystemService` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `efd::IBase` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 66 | - |
| 4 | `egf::`<br>`IPropertyCallback` | 32 | -1 | 0 | 1 | 64 | yes |
| 5 | `efd::MemObject` | 40 | -1 | 0 | 0 | 66 | - |
| 6 | `IWorldServiceCallback` | 40 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x34 | `bool` | `m_bEnabled` |  |
| +0x35 | `bool` | `m_bReady` |  |
| +0x36 | `bool` | `m_bVisible` |  |
| +0x38 | `unsigned` | `m_nMap` |  |
| +0x40 | `ATL::CAtlMap<efd::`<br>`UInt64, efd::`<br>`SmartPointer<egf::`<br>`Entity> >` | `m_mapQueued` |  |
| +0x88 | `std::map<unsigned,`<br>`Unk_HwiMapData>` | `m_maps` | keyed by map id<br>(less<unsigned> in the<br>exe) |
| +0x98 | `int` | `m_nNextId` |  |
| +0xa0 | `std::list<`<br>`Unk_HwiPending>` | `m_listPending` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1413d7960` | `virtual void vfunc_0(`<br>`int nMap)` |
| 1 | own | `vfunc_1` | `0x1413d7cf0` | `virtual void vfunc_1(`<br>`int nMap)` |
| 2 | own | `~HardwareInstancingService` | `0x1413d43d0` | `virtual`<br>`~HardwareInstancingService(`<br>`)` |
| 3 | own | `vfunc_3` | `0x1413d7990` | `virtual void vfunc_3(`<br>`int nMap)` |
| 4 | own | `vfunc_4` | `0x1413d7d00` | `virtual void vfunc_4(`<br>`int nMap)` |
| 5 | own | `GetDisplayName` | `0x1413d4470` | `virtual const char*`<br>`GetDisplayName()`<br>`const` |
| 6 | own | `OnPreInit` | `0x1413d4490` | `virtual efd::`<br>`SyncResult OnPreInit(`<br>`efd::`<br>`IDependencyRegistrar*`<br>`pRegistrar)` |
| 7 | own | `OnInit` | `0x1413d4520` | `virtual efd::`<br>`AsyncResult OnInit()` |
| 8 | own | `OnTick` | `0x1413d45a0` | `virtual efd::`<br>`AsyncResult OnTick()` |
| 9 | own | `OnShutdown` | `0x1413d45d0` | `virtual efd::`<br>`AsyncResult`<br>`OnShutdown()` |
| 10 | own | `OnPropertyUpdate` | `0x1413d4680` | `virtual void`<br>`OnPropertyUpdate(`<br>`const efd::ClassID&`<br>`callerID, egf::`<br>`Entity* pEntity,`<br>`const egf::PropertyID&`<br>`propertyID, const`<br>`egf::IProperty*`<br>`pProperty, const efd::`<br>`UInt32 tags)` |

### Vftable `0x142f0c198` · subobject +0x0 · 16 slots

COL `0x143298570` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413eb850` | `HardwareInstancingService::DeleteThis` | - |
| 1 | `0x1413ec660` | `HardwareInstancingService::IncRefCount` | - |
| 2 | `0x1413eb810` | `HardwareInstancingService::DecRefCount` | - |
| 3 | `0x1413ebce0` | `HardwareInstancingService::GetRefCount` | - |
| 4 | `0x1413ed480` | `HardwareInstancingService::TypeCast` | - |
| 5 | `0x1413ed430` | `HardwareInstancingService::TypeCast` | - |
| 6 | `0x1413ebaf0` | `HardwareInstancingService::GetClassDesc` | - |
| 7 | `0x1409f2f80` | `efd::IBase::GetClassID` | - |
| 8 | `0x1413eb610` | `HardwareInstancingService::`<br>`~HardwareInstancingService` | yes |
| 9 | `0x14209cf70` | `efd::ISystemService::OnServiceRegistered` | - |
| 10 | `0x14209cf50` | `efd::ISystemService::OnPreInit` | - |
| 11 | `0x1413d4490` | `HardwareInstancingService::OnPreInit` | yes |
| 12 | `0x1413d4520` | `HardwareInstancingService::OnInit` | yes |
| 13 | `0x1413d45a0` | `HardwareInstancingService::OnTick` | yes |
| 14 | `0x1413d45d0` | `HardwareInstancingService::OnShutdown` | yes |
| 15 | `0x1413d4470` | `HardwareInstancingService::GetDisplayName` | yes |

### Vftable `0x142f0c220` · subobject +0x20 · 2 slots

COL `0x143298668` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413d4680` | `HardwareInstancingService::OnPropertyUpdate` | yes |
| 1 | `0x1413eb378` | `HardwareInstancingService::`<br>`~HardwareInstancingService` | yes |

### Vftable `0x142f0c238` · subobject +0x28 · 8 slots

COL `0x143298690` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1413d7960` | `HardwareInstancingService::vfunc_0` | yes |
| 1 | `0x1413d7cf0` | `HardwareInstancingService::vfunc_1` | yes |
| 2 | `0x140a184f0` | `IWorldServiceCallback::vfunc_2` | - |
| 3 | `0x1413d7990` | `HardwareInstancingService::vfunc_3` | yes |
| 4 | `0x1413d7d00` | `HardwareInstancingService::vfunc_4` | yes |
| 5 | `0x140a184e0` | `IWorldServiceCallback::vfunc_5` | - |
| 6 | `0x140a18550` | `IWorldServiceCallback::vfunc_6` | - |
| 7 | `0x140a18520` | `IWorldServiceCallback::vfunc_7` | - |

Vftable symbol(s): `??_7HardwareInstancingService@@6BISystemService@efd@@@`, `??_7HardwareInstancingService@@6BIPropertyCallback@egf@@@`, `??_7HardwareInstancingService@@6BIWorldServiceCallback@@@`

*Other unit-local views:* `src/ms2/client/ms2/alphaanimation.cpp:99`, `src/ms2/placeholder/hardwareinstancingservice.h:8`

## HeatShimmerRenderStep

**class** · size 0xa0 (scan) · bases `PostProcessEffect` (source) · vftable `0x142f502c0` · source `src/ms2/client/ms2/postprocessing/postprocessingservice.h:311` · status partial

RTTI `HeatShimmerRenderStep` · TD `0x143a93078` · 1 RTTI vftables, 23 slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `PostProcessEffect` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiDefaultClickRenderStep` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiClickRenderStep` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiRenderStep` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~HeatShimmerRenderStep` | `0x1416a1a10` | `virtual`<br>`~HeatShimmerRenderStep(`<br>`)` |
| 1 | own | `GetRTTI` | `0x1416a1c20` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 13 | own | `vfunc_13` | `0x1416a1c40` | `virtual bool vfunc_13(`<br>`)` |
| 14 | own | `vfunc_14` | `0x1416a1c30` | `virtual bool vfunc_14(`<br>`)` |
| 15 | own | `vfunc_15` | `0x1416a1a40` | `virtual bool vfunc_15(`<br>`unsigned int a, void*`<br>`b)` |

### Vftable `0x142f502c0` · subobject +0x0 · 23 slots

COL `0x1432af520` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416a1bc0` | `HeatShimmerRenderStep::`<br>`~HeatShimmerRenderStep` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1416a1c20` | `HeatShimmerRenderStep::GetRTTI` | yes |
| 3 | `0x141d44560` | `NiClickRenderStep::SetOutputRenderTargetGroup` | - |
| 4 | `0x141d44380` | `NiClickRenderStep::GetOutputRenderTargetGroup` | - |
| 5 | `0x141d44370` | `NiClickRenderStep::GetNumObjectsDrawn` | - |
| 6 | `0x141d44360` | `NiClickRenderStep::GetCullTime` | - |
| 7 | `0x141d443e0` | `NiClickRenderStep::GetRenderTime` | - |
| 8 | `0x141d44460` | `NiClickRenderStep::ReleaseCaches` | - |
| 9 | `0x141d443f0` | `NiClickRenderStep::PerformRendering` | - |
| 10 | `0x141d441d0` | `NiRenderStep::GetFrameID` | - |
| 11 | `0x141d2b3c0` | `NiDefaultClickRenderStep::GetRenderClicks` | - |
| 12 | `0x141d444a0` | `NiClickRenderStep::RenderClicks` | - |
| 13 | `0x1416a1c40` | `HeatShimmerRenderStep::vfunc_13` | yes |
| 14 | `0x1416a1c30` | `HeatShimmerRenderStep::vfunc_14` | yes |
| 15 | `0x1416a1a40` | `HeatShimmerRenderStep::vfunc_15` | yes |
| 16 | `0x1416a2b50` | `PostProcessEffect::vfunc_16` | yes |
| 17 | `0x140c8f840` | `PostProcessEffect::vfunc_17` | yes |
| 18 | `0x140c8f810` | `PostProcessEffect::vfunc_18` | yes |
| 19 | `0x140c8f920` | `PostProcessEffect::vfunc_19` | yes |
| 20 | `0x140c8f930` | `PostProcessEffect::vfunc_20` | yes |
| 21 | `0x140c8f910` | `PostProcessEffect::vfunc_21` | yes |
| 22 | `0x140c8f940` | `PostProcessEffect::vfunc_22` | yes |

Vftable symbol(s): `??_7HeatShimmerRenderStep@@6B@`

## HoldAction

**class** · size 0x28 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0808` · source `src/ms2/client/ms2/actionkeyobject.h:339` · status full

RTTI `HoldAction` · TD `0x143a684e0` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `int` | `m_n1c` |  |
| +0x20 | `int` | `m_nNpcId` |  |
| +0x24 | `float` | `m_f24` |  |

### Vftable `0x142db0808` · subobject +0x0 · 13 slots

COL `0x1432535a0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966140` | `HoldAction::~HoldAction` | - |
| 1 | `0x14095c060` | `HoldAction::vfunc_1` | - |
| 2 | `0x14095c2f0` | `HoldAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095c540` | `HoldAction::vfunc_5` | - |
| 6 | `0x14095c560` | `HoldAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x14095c6b0` | `HoldAction::vfunc_10` | - |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7HoldAction@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mouseinteract.cpp:37`

## Holder

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/worldservice_4.cpp:471` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CString` | `m_str` |  |

*Other unit-local views:* `src/ms2/client/ms2/worldservice_4.cpp:480`, `src/ms2/client/ms2/worldservice_6.cpp:256`

## HoldPCAction

**class** · size 0x20 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0878` · source `src/ms2/client/ms2/actionkeyobject.h:356` · status full

RTTI `HoldPCAction` · TD `0x143a68508` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_n18` |  |
| +0x1c | `float` | `m_f1c` |  |

### Vftable `0x142db0878` · subobject +0x0 · 13 slots

COL `0x143253628` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966180` | `HoldPCAction::~HoldPCAction` | - |
| 1 | `0x14095c720` | `HoldPCAction::vfunc_1` | - |
| 2 | `0x14095c9a0` | `HoldPCAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095cab0` | `HoldPCAction::vfunc_5` | - |
| 6 | `0x14095cad0` | `HoldPCAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x14095cb70` | `HoldPCAction::vfunc_10` | - |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7HoldPCAction@@6B@`

## HomeBlockManager

**class** · size 0x58 (pin) · bases `TSingleton<HomeBlockManager>` (source) · vftable `0x142dc7668` · source `src/ms2/client/ms2/homeblockmanager.h:19` · status partial

RTTI `and` · TD `0x143a6ac08` · 1 RTTI vftables, 1 slots · flags: offsets-incomplete, rtti-vftables

> // HomeBlockManager, RTTI and allocation size verified from the executable.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`HomeBlockManager>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `CLockCriticalSection` | `m_lock` |  |
| +0x48 | `std::map<unsigned`<br>`__int64, HomePtr> m_byId,` | `m_byAccount` | unsigned keys:<br>less<unsigned __int64><br>0x14044a540 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~HomeBlockManager` | - | `virtual ~HomeBlockManager()` |

### Vftable `0x142dc7668` · subobject +0x0 · 1 slots

COL `0x143259a70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a4a730` | `HomeBlockManager::~HomeBlockManager` | yes |

Vftable symbol(s): `??_7HomeBlockManager@@6B@`

## HomemadeCubeAction

**class** · size 0x50 (pin) · bases `FunctionCubeAction` (source) · vftable `0x142db0a48` · source `src/ms2/client/ms2/actionkeyobject.h:419` · status full

RTTI `HomemadeCubeAction` · TD `0x143a685b0` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `FunctionCubeAction` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `ATL::CAtlArray<MS2Ptr<`<br>`CHomemadeCubeObject> >` | `m_cubes` | nearby own homemade cubes |

### Vftable `0x142db0a48` · subobject +0x0 · 13 slots

COL `0x143253858` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409661c0` | `HomemadeCubeAction::~HomemadeCubeAction` | - |
| 1 | `0x14095dd20` | `HomemadeCubeAction::vfunc_1` | - |
| 2 | `0x14095e0d0` | `HomemadeCubeAction::vfunc_2` | - |
| 3 | `0x14095e430` | `HomemadeCubeAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x14095e0f0` | `HomemadeCubeAction::vfunc_5` | - |
| 6 | `0x14095e110` | `HomemadeCubeAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x14095e3d0` | `HomemadeCubeAction::vfunc_8` | - |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x14095e420` | `HomemadeCubeAction::vfunc_10` | - |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7HomemadeCubeAction@@6B@`

## HttpDownloadCallback

**class** · size 0x18 (pin) · bases `IBindStatusCallback` (source) · vftable `0x142f8a948` · source `src/ms2/client/ms2/httpdownloadcallback.h:51` · status full

RTTI `HttpDownloadCallback` · TD `0x143a977f0` · 1 RTTI vftables, 12 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `IBindStatusCallback` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `IUnknown` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_ref` |  |
| +0x10 | `XBindStatusCallback*` | `m_pOwner` |  |

### Vftable `0x142f8a948` · subobject +0x0 · 12 slots

COL `0x1432bb3b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14187b350` | `HttpDownloadCallback::QueryInterface` | - |
| 1 | `0x1418786f0` | `HttpDownloadCallback::AddRef` | - |
| 2 | `0x14187bb30` | `HttpDownloadCallback::Release` | - |
| 3 | `0x14187b200` | `HttpDownloadCallback::OnStartBinding` | - |
| 4 | `0x14187a380` | `HttpDownloadCallback::GetPriority` | - |
| 5 | `0x14187b140` | `HttpDownloadCallback::OnLowResource` | - |
| 6 | `0x14187b1b0` | `HttpDownloadCallback::OnProgress` | - |
| 7 | `0x14187b240` | `HttpDownloadCallback::OnStopBinding` | - |
| 8 | `0x141879550` | `HttpDownloadCallback::GetBindInfo` | - |
| 9 | `0x14187b0f0` | `HttpDownloadCallback::OnDataAvailable` | - |
| 10 | `0x14187b170` | `HttpDownloadCallback::OnObjectAvailable` | - |
| 11 | `0x141878660` | `HttpDownloadCallback::~HttpDownloadCallback` | - |

Vftable symbol(s): `??_7HttpDownloadCallback@@6B@`

## IAvatarObjectEventListener

**class** · size unknown · vftable `0x142dc04c8` · source `src/ms2/client/ms2/clonecube.h:25` · status partial

RTTI `IAvatarObjectEventListener` · TD `0x143a69ff0` · 1 RTTI vftables, 5 slots · 5 recovered slots · flags: size-unknown, no-fields, rtti-vftables

> // IAvatarObjectEventListener (RTTI, vftable 0x142dc04c8, 5 slots, no dtor): the UI owner of an avatar object

### Vftable `0x142dc04c8` · subobject +0x0 · 5 slots

COL `0x143257a28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1409f7ee0` | `IAvatarObjectEventListener::vfunc_0` | - |
| 1 | `0x1409f7ef0` | `IAvatarObjectEventListener::vfunc_1` | - |
| 2 | `0x1409f7eb0` | `IAvatarObjectEventListener::vfunc_2` | - |
| 3 | `0x1409f7ed0` | `IAvatarObjectEventListener::vfunc_3` | - |
| 4 | `0x1409f7ec0` | `IAvatarObjectEventListener::vfunc_4` | - |

Vftable symbol(s): `??_7IAvatarObjectEventListener@@6B@`

## iContentProcessing3D

**class** · size unknown · vftable unknown · source `src/ms2/client/ms2/pathengine/pathengineglue.h:63` · status partial

flags: size-unknown, no-fields

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `getVersionAttributes` | - | `virtual const char*`<br>`const*`<br>`getVersionAttributes()`<br>`const = 0` |
| 1 | own | `getInterfaceMinorVersion` | - | `virtual tSigned32`<br>`getInterfaceMinorVersion(`<br>`) const = 0` |
| 2 | own | `getReleaseNumbers` | - | `virtual void`<br>`getReleaseNumbers(`<br>`tSigned32&`<br>`majorReleaseNumber,`<br>`tSigned32&`<br>`minorReleaseNumber,`<br>`tSigned32&`<br>`internalReleaseNumber)`<br>`const = 0` |
| 3 | own | `setErrorHandler` | - | `virtual void`<br>`setErrorHandler(`<br>`iErrorHandler* handler)`<br>`= 0` |
| 4 | own | `getInterfaceMajorVersion` | - | `virtual tSigned32`<br>`getInterfaceMajorVersion(`<br>`) const = 0` |
| 5 | own | `getErrorHandler` | - | `virtual iErrorHandler*`<br>`getErrorHandler() = 0` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()`<br>`= 0` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7()`<br>`= 0` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8()`<br>`= 0` |
| 9 | own | `buildGround` | - | `virtual iMesh*`<br>`buildGround(const`<br>`iFaceVertexMesh* const*`<br>`meshObjectPointers,`<br>`tSigned32`<br>`numberOfMeshObjects,`<br>`const iSolidObjects*`<br>`solids, tSigned32`<br>`extrudeHeight, tSigned32`<br>`maxStepH` |

## IDistanceCalculator

**class** · size unknown · vftable `0x142d17570` · source `src/ms2/client/ms2/hitcontrol.cpp:17` · status partial

RTTI `IDistanceCalculator` · TD `0x143a558f8` · 1 RTTI vftables, 1 slots · flags: unit-local-view, size-unknown, no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | - | `virtual float vfunc_0(float fDelta,`<br>`float fTime, float fDuration, float`<br>`fDistance) = 0` |

### Vftable `0x142d17570` · subobject +0x0 · 1 slots

COL `0x143229cc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7IDistanceCalculator@@6B@`

*Other unit-local views:* `src/ms2/commonfiles/commonutil.cpp:133`

## IEquipModelForceApplier

**class** · size 0x18 (pin) · bases `NiRefObject` (source) · vftable `0x142ec1250` · source `src/ms2/client/ms2/equipmodelforceapplier.h:13` · status full

RTTI `IEquipModelForceApplier` · TD `0x143a84240` · 1 RTTI vftables, 3 slots · 3 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `CEquipModel*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~IEquipModelForceApplier` | `0x141209610` | `virtual`<br>`~IEquipModelForceApplier(`<br>`)` |
| 2 | own | `OnTick` | - | `virtual void OnTick(`<br>`double fDeltaTime) = 0` |

### Vftable `0x142ec1250` · subobject +0x0 · 3 slots

COL `0x14328bda8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14120a810` | `IEquipModelForceApplier::`<br>`~IEquipModelForceApplier` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7IEquipModelForceApplier@@6B@`

## IItemCustomizeEventListener

**class** · size 0x18 (pin) · vftable `0x142e6f3a0` · source `src/ms2/client/ms2/uibeautyshopstyledialog.h:31` · status full

RTTI `IItemCustomizeEventListener` · TD `0x143a7cfd0` · 1 RTTI vftables, 6 slots · 6 recovered slots · flags: offsets-incomplete, rtti-vftables

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `int` | `m_08` |  |
| +0x0c | `int` | `m_0c` | 1 |
| - | `int` | `m_10` |  |
| +0x14 | `int` | `m_14` | 1 |

### Vftable `0x142e6f3a0` · subobject +0x0 · 6 slots

COL `0x14327e1c8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f0b6e0` | `IItemCustomizeEventListener::vfunc_0` | - |
| 1 | `0x140f0b700` | `IItemCustomizeEventListener::vfunc_1` | - |
| 2 | `0x140f0b6a0` | `IItemCustomizeEventListener::vfunc_2` | - |
| 3 | `0x140f0b660` | `IItemCustomizeEventListener::vfunc_3` | - |
| 4 | `0x140f0b680` | `IItemCustomizeEventListener::vfunc_4` | - |
| 5 | `0x140f0b6c0` | `IItemCustomizeEventListener::vfunc_5` | - |

Vftable symbol(s): `??_7IItemCustomizeEventListener@@6B@`

## ImageLoaderParam

**class** · size 0x28 (pin) · bases `CPtred` (source) · vftable `0x142dc9c18` · source `src/ms2/client/ms2/asyncimageloader.cpp:68` · status partial

RTTI `ImageLoaderParam` · TD `0x143a6ade0` · 1 RTTI vftables, 2 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_18` | the file |
| +0x20 | `efd::SmartPointer<NiTexture>` | `m_20` | the loaded texture |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ImageLoaderParam` | `0x140a5aa70` | `virtual`<br>`~ImageLoaderParam()` |

### Vftable `0x142dc9c18` · subobject +0x0 · 2 slots

COL `0x14325a0e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a5aeb0` | `ImageLoaderParam::~ImageLoaderParam` | yes |
| 1 | `0x140a5afa0` | `ImageLoaderParam::vfunc_1` | - |

Vftable symbol(s): `??_7ImageLoaderParam@@6B@`

## IMessageStatics

**struct** · size unknown · bases `efd::IMessage` (source) · vftable unknown · source `src/ms2/client/ms2/cubemapinformationservice_tail14.cpp:787` · status partial

flags: unit-local-view, size-unknown

## IndividualArenaData

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142d55b98` · source `src/ms2/client/ms2/individualarenadata.h:15` · status full

RTTI `IndividualArenaData` · TD `0x143a5cba0` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: rtti-vftables

> // One row. RTTI IndividualArenaData, 0x50 bytes, base CPtred; vftable 1 slot (dtor; deleting dtor 0x14051b180).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nArenaType` | "arenaType" |
| +0x1c | `int` | `m_nNameId` | "arenaName" (string id) |
| +0x20 | `int` | `m_nDetailId` | "arenaDetail" (string id) |
| +0x24 | `int` | `m_24` | (never written) |
| +0x28 | `CString` | `m_strBannerPath` | "bannerPath" |
| +0x30 | `unsigned int` | `m_nFieldID` | "fieldID" |
| +0x34 | `int` | `m_nPlayerCount` | "playerCount" |
| +0x38 | `unsigned int` | `m_nRewardItemId1` | "rewardItemId1" |
| +0x3c | `int` | `m_nReward1Winner` |  |
| +0x40 | `int` | `m_nReward1Loser` |  |
| +0x44 | `unsigned int` | `m_nRewardItemId2` | "rewardItemId2" |
| +0x48 | `int` | `m_nReward2Winner` |  |
| +0x4c | `int` | `m_nReward2Loser` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~IndividualArenaData` | `0x14051a220` | `virtual`<br>`~IndividualArenaData(`<br>`)` |

### Vftable `0x142d55b98` · subobject +0x0 · 1 slots

COL `0x14323a828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14051b180` | `IndividualArenaData::~IndividualArenaData` | yes |

Vftable symbol(s): `??_7IndividualArenaData@@6B@`

## INodeMovement

**class** · size 0x60 (pin) · bases `CPtred` (source) · vftable `0x142f45cd8` · source `src/ms2/client/ms2/orbmovement.h:11` · status partial

RTTI `INodeMovement` · TD `0x143a91c38` · 1 RTTI vftables, 3 slots · flags: rtti-vftables

> // orbmovement.h - the effect node movements (RTTI .?AVINodeMovement@@ 0x60 bytes vftable 0x142f45cd8, COrbMovement,

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `NiTransform` | `m_kTransform` | current transform (rotate +0x18,<br>translate +0x3c) |
| +0x4c | `int` | `m_bInitialized` |  |
| +0x50 | `float` | `m_fVelocity` |  |
| +0x54 | `float` | `m_fMaxLength` |  |
| +0x58 | `float` | `m_fMinLength` |  |
| +0x5c | `float` | `m_fRate` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~INodeMovement` | `0x141626240` | `virtual ~INodeMovement()` |
| 1 | own | `vfunc_1` | - | `virtual INodeMovement*`<br>`vfunc_1() const = 0` |
| 2 | own | `vfunc_2` | - | `virtual NiTransform`<br>`vfunc_2(double dTime, const`<br>`NiTransform& kTarget) = 0` |

### Vftable `0x142f45cd8` · subobject +0x0 · 3 slots

COL `0x1432acb28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1416262f0` | `INodeMovement::~INodeMovement` | yes |
| 1 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 2 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |

Vftable symbol(s): `??_7INodeMovement@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/effectservice.h:102`

## InteractAction

**class** · size 0x28 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db0480` · source `src/ms2/client/ms2/actionkeyobject.h:198` · status partial

RTTI `InteractAction` · TD `0x143a68380` · 1 RTTI vftables, 14 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_strObjectId` |  |
| +0x20 | `int` | `m_n20` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 13 | own | `vfunc_13` | - | `virtual int vfunc_13(CInteractObject*`<br>`pObject)` |

### Vftable `0x142db0480` · subobject +0x0 · 14 slots

COL `0x143253160` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966200` | `InteractAction::~InteractAction` | - |
| 1 | `0x140958120` | `InteractAction::vfunc_1` | - |
| 2 | `0x1409582b0` | `InteractAction::vfunc_2` | - |
| 3 | `0x140958cb0` | `InteractAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x140958a60` | `InteractAction::vfunc_5` | - |
| 6 | `0x140958a80` | `InteractAction::vfunc_6` | - |
| 7 | `0x140958c50` | `InteractAction::vfunc_7` | - |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140958d50` | `InteractAction::vfunc_12` | - |
| 13 | `0x140958e20` | `InteractAction::vfunc_13` | yes |

Vftable symbol(s): `??_7InteractAction@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/mouseinteract.cpp:39`

## InteractNpcAction

**class** · size 0x28 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db04f8` · source `src/ms2/client/ms2/actionkeyobject.h:218` · status full

RTTI `InteractNpcAction` · TD `0x143a683a8` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `Unk_WsC_GameObj*` | `m_pNpc` |  |
| +0x20 | `int` | `m_n20` |  |

### Vftable `0x142db04f8` · subobject +0x0 · 13 slots

COL `0x1432531e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966240` | `InteractNpcAction::~InteractNpcAction` | - |
| 1 | `0x140959020` | `InteractNpcAction::vfunc_1` | - |
| 2 | `0x140959060` | `InteractNpcAction::vfunc_2` | - |
| 3 | `0x140959310` | `InteractNpcAction::vfunc_3` | - |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x140959220` | `InteractNpcAction::vfunc_5` | - |
| 6 | `0x140959240` | `InteractNpcAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x1409592e0` | `InteractNpcAction::vfunc_9` | - |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140967a50` | `InteractNpcAction::vfunc_11` | - |
| 12 | `0x140959630` | `InteractNpcAction::vfunc_12` | - |

Vftable symbol(s): `??_7InteractNpcAction@@6B@`

## InvalidCallException

**class** · size 0x18 (scan) · bases `std::exception` (source) · vftable `0x142d5f498` · source `src/ms2/client/ms2/itemcustomizecontroller_2.cpp:61` · status partial

RTTI `InvalidCallException` · TD `0x143a5d398` · 1 RTTI vftables, 2 slots · flags: unit-local-view, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `std::exception` | 0 | -1 | 0 | 0 | 64 | yes |

### Vftable `0x142d5f498` · subobject +0x0 · 2 slots

COL `0x14323bb98` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14056f220` | `InvalidCallException::~InvalidCallException` | - |
| 1 | `0x1402e0ff0` | `std::exception::what` | - |

Vftable symbol(s): `??_7InvalidCallException@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/ugcmanager_4.cpp:217`, `src/ms2/client/ms2/ugcmanager_5.cpp:29`, `src/ms2/commonfiles/itemdatatable.cpp:232`

## InvenSlot

**class** · size 0xa0 (pin) · bases `MS2DragSlot`, `UIQuestEventListener` (source) · vftable `0x142f0ebf8` · source `src/ms2/client/ms2/invenslot.h:22` · status full

RTTI `InvenSlot` · TD `0x143a8a538` · 3 RTTI vftables, 41 slots · 27 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |
| 7 | `UIQuestEventListener` | 144 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x98 | `__int64` | `m_nItemUid` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x14140a490` | `virtual int vfunc_0(void* p)`<br>`override` |
| 1 | own | `~InvenSlot` | `0x141405840` | `virtual ~InvenSlot()` |
| 2 | own | `vfunc_o178_1` | `0x141405e50` | `virtual void vfunc_o178_1(`<br>`void* p) override` |
| 3 | own | `vfunc_o178_2` | `0x141405e20` | `virtual void vfunc_o178_2(`<br>`void* p) override` |
| 4 | own | `vfunc_o178_5` | `0x141405e80` | `virtual void vfunc_o178_5(`<br>`void* p) override` |
| 6 | own | `vfunc_6` | `0x141405cb0` | `virtual void vfunc_6(void* p)`<br>`override` |
| 8 | own | `vfunc_8` | `0x14140ae90` | `virtual int vfunc_8(void* p)`<br>`override` |
| 11 | own | `vfunc_11` | `0x141405eb0` | `virtual int vfunc_11()`<br>`override` |
| 13 | own | `vfunc_13` | `0x141405f20` | `virtual int vfunc_13()`<br>`override` |
| 14 | own | `vfunc_14` | `0x141406a60` | `virtual int vfunc_14()`<br>`override` |
| 15 | own | `vfunc_15` | `0x141407a20` | `virtual int vfunc_15()`<br>`override` |
| 17 | own | `vfunc_17` | `0x141407ab0` | `virtual int vfunc_17()`<br>`override` |
| 18 | own | `vfunc_18` | `0x141407c80` | `virtual int vfunc_18(void* p)`<br>`override` |
| 20 | own | `vfunc_20` | `0x141408cd0` | `virtual int vfunc_20()`<br>`override` |
| 21 | own | `vfunc_21` | `0x141408ea0` | `virtual int vfunc_21()`<br>`override` |
| 22 | own | `vfunc_22` | `0x14140b030` | `virtual CStringW vfunc_22()`<br>`override` |
| 23 | own | `vfunc_23` | `0x14140b630` | `virtual void vfunc_23(void*`<br>`p) override` |
| 24 | own | `vfunc_24` | `0x14140b680` | `virtual void vfunc_24(void*`<br>`p) override` |
| 25 | own | `vfunc_25` | `0x141408c50` | `virtual MS2Ptr<CItem>`<br>`vfunc_25() override` |
| 26 | own | `vfunc_26` | `0x1414092c0` | `virtual int vfunc_26(MS2Ptr<`<br>`CItem> spItem)` |

### Vftable `0x142f0eb08` · subobject +0x0 · 27 slots

COL `0x1432990c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14140e960` | `InvenSlot::~InvenSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14140e9c0` | `InvenSlot::GetClassDesc` | - |
| 3 | `0x14140eaf0` | `InvenSlot::TypeCast` | - |
| 4 | `0x14140eb40` | `InvenSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x141405cb0` | `InvenSlot::vfunc_6` | yes |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x14140ae90` | `InvenSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x141405eb0` | `InvenSlot::vfunc_11` | yes |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x141405f20` | `InvenSlot::vfunc_13` | yes |
| 14 | `0x141406a60` | `InvenSlot::vfunc_14` | yes |
| 15 | `0x141407a20` | `InvenSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x141407ab0` | `InvenSlot::vfunc_17` | yes |
| 18 | `0x141407c80` | `InvenSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x141408cd0` | `InvenSlot::vfunc_20` | yes |
| 21 | `0x141408ea0` | `InvenSlot::vfunc_21` | yes |
| 22 | `0x14140b030` | `InvenSlot::vfunc_22` | yes |
| 23 | `0x14140b630` | `InvenSlot::vfunc_23` | yes |
| 24 | `0x14140b680` | `InvenSlot::vfunc_24` | yes |
| 25 | `0x141408c50` | `InvenSlot::vfunc_25` | yes |
| 26 | `0x1414092c0` | `InvenSlot::vfunc_26` | yes |

### Vftable `0x142f0ebe8` · subobject +0x78 · 1 slots

COL `0x143299170` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14140a490` | `InvenSlot::vfunc_0` | yes |

### Vftable `0x142f0ebf8` · subobject +0x90 · 13 slots

COL `0x143299198` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14140e950` | `InvenSlot::~InvenSlot` | yes |
| 1 | `0x141405e50` | `InvenSlot::vfunc_o178_1` | yes |
| 2 | `0x141405e20` | `InvenSlot::vfunc_o178_2` | yes |
| 3 | `0x140bfc750` | `UIQuestEventListener::vfunc_o178_3` | yes |
| 4 | `0x140bfc770` | `UIQuestEventListener::vfunc_o178_4` | yes |
| 5 | `0x141405e80` | `InvenSlot::vfunc_o178_5` | yes |
| 6 | `0x140bfc760` | `UIQuestEventListener::vfunc_o178_6` | yes |
| 7 | `0x140bfc740` | `UIQuestEventListener::vfunc_o178_7` | yes |
| 8 | `0x140bfc6e0` | `UIQuestEventListener::vfunc_o178_8` | yes |
| 9 | `0x140bfc700` | `UIQuestEventListener::vfunc_o178_9` | yes |
| 10 | `0x140bfc6f0` | `UIQuestEventListener::vfunc_o178_10` | yes |
| 11 | `0x140bfc710` | `UIQuestEventListener::vfunc_o178_11` | yes |
| 12 | `0x140bfc780` | `UIQuestEventListener::vfunc_o178_12` | yes |

Vftable symbol(s): `??_7InvenSlot@@6B@`, `??_7InvenSlot@@6BBindData@NotifyContext@@@`, `??_7InvenSlot@@6BITooltip@@@`

*Other unit-local views:* `src/ms2/client/ms2/uiblackmarketpage.cpp:143`, `src/ms2/client/ms2/uiplayinstrumentdialog.cpp:363`, `src/ms2/client/ms2/uishopdialog.cpp:338`

## InventorySlotBag

**class** · size 0xa0 (pin) · bases `DragSlotBag`, `UIItemEventListener`, `UIUGCEventListener` (source) · vftable `0x142f0eed8` (base subobject) · source `src/ms2/client/ms2/invenslot.h:77` · status full

RTTI `InventorySlotBag` · TD `0x143a8a558` · 3 RTTI vftables, 60 slots · 17 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 5 | `UIItemEventListener` | 136 | -1 | 0 | 0 | 64 | yes |
| 6 | `UIUGCEventListener` | 144 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x98 | `int` | `m_nTab` |  |
| +0x9c | `int` | `m_nPendingSlot` | (-1) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~InventorySlotBag` | `0x14140eee0` | `virtual`<br>`~InventorySlotBag()` |
| 1 | own | `vfunc_il1` | `0x14140efe0` | `virtual int vfunc_il1()`<br>`override` |
| 2 | own | `vfunc_2` | `0x14140f140` | `virtual void vfunc_2(`<br>`void* p) override` |
| 3 | own | `vfunc_3` | `0x14140f200` | `virtual void vfunc_3(`<br>`void* p, bool b) override` |
| 4 | own | `vfunc_4` | `0x14140f2a0` | `virtual void vfunc_4(`<br>`void* p, int n) override` |
| 5 | own | `vfunc_5` | `0x14140f340` | `virtual void vfunc_5(`<br>`void* p, int n) override` |
| 6 | own | `vfunc_ugc_2` | `0x14140f030` | `virtual void vfunc_ugc_2(`<br>`void* p, CString str)`<br>`override` |
| 16 | own | `vfunc_16` | `0x14140f8a0` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)`<br>`override` |
| 21 | own | `vfunc_21` | `0x14140f480` | `virtual void vfunc_21(`<br>`void* p) override` |
| 22 | own | `vfunc_22` | `0x14140f510` | `virtual void vfunc_22(`<br>`void* p) override` |

### Vftable `0x142f0eed8` · subobject +0x0 · 17 slots

COL `0x1432991c0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14140fd10` | `InventorySlotBag::~InventorySlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14140fd70` | `InventorySlotBag::GetClassDesc` | - |
| 3 | `0x14140fde0` | `InventorySlotBag::TypeCast` | - |
| 4 | `0x14140fe30` | `InventorySlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x1422cd120` | `DragSlotBag::vfunc_15` | - |
| 16 | `0x14140f8a0` | `InventorySlotBag::vfunc_16` | yes |

### Vftable `0x142f0ef68` · subobject +0x88 · 35 slots

COL `0x143299290` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14140fcf0` | `InventorySlotBag::~InventorySlotBag` | yes |
| 1 | `0x14140efe0` | `InventorySlotBag::vfunc_il1` | yes |
| 2 | `0x14140f140` | `InventorySlotBag::vfunc_2` | yes |
| 3 | `0x14140f200` | `InventorySlotBag::vfunc_3` | yes |
| 4 | `0x14140f2a0` | `InventorySlotBag::vfunc_4` | yes |
| 5 | `0x14140f340` | `InventorySlotBag::vfunc_5` | yes |
| 6 | `0x140be54c0` | `UIItemEventListener::vfunc_il6` | - |
| 7 | `0x140be54e0` | `UIItemEventListener::vfunc_il7` | - |
| 8 | `0x140be54d0` | `UIItemEventListener::vfunc_il8` | - |
| 9 | `0x140be54f0` | `UIItemEventListener::vfunc_9` | - |
| 10 | `0x140be5520` | `UIItemEventListener::vfunc_10` | - |
| 11 | `0x140be5510` | `UIItemEventListener::vfunc_il11` | - |
| 12 | `0x140be5530` | `UICharacterCreateDialog::vfunc_12` | yes |
| 13 | `0x140be5500` | `UIItemEventListener::vfunc_il13` | - |
| 14 | `0x140be5570` | `UIItemEventListener::vfunc_14` | - |
| 15 | `0x140be55a0` | `UIItemEventListener::vfunc_15` | - |
| 16 | `0x140be5580` | `UIItemEventListener::vfunc_16` | - |
| 17 | `0x140be5590` | `UIItemEventListener::vfunc_17` | - |
| 18 | `0x140be5540` | `UIItemEventListener::vfunc_18` | - |
| 19 | `0x140be5560` | `UIItemEventListener::vfunc_19` | - |
| 20 | `0x140be5550` | `UIItemEventListener::vfunc_20` | - |
| 21 | `0x14140f480` | `InventorySlotBag::vfunc_21` | yes |
| 22 | `0x14140f510` | `InventorySlotBag::vfunc_22` | yes |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x140be5410` | `UIItemEventListener::vfunc_24` | - |
| 25 | `0x140be5430` | `UIItemEventListener::vfunc_25` | - |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

### Vftable `0x142f0f088` · subobject +0x90 · 8 slots

COL `0x1432992b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14140fcfc` | `InventorySlotBag::~InventorySlotBag` | yes |
| 1 | `0x140bc0ab0` | `UIUGCEventListener::vfunc_ugc_1` | - |
| 2 | `0x14140f030` | `InventorySlotBag::vfunc_ugc_2` | yes |
| 3 | `0x1413391e0` | `UIUGCEventListener::vfunc_ugc_3` | - |
| 4 | `0x140bc0ae0` | `UIUGCEventListener::vfunc_ugc_4` | - |
| 5 | `0x140bc0a70` | `UIUGCEventListener::vfunc_ugc_5` | - |
| 6 | `0x140bc0af0` | `UIUGCEventListener::vfunc_ugc_6` | - |
| 7 | `0x140bc0b00` | `UIUGCEventListener::vfunc_ugc_7` | - |

Vftable symbol(s): `??_7InventorySlotBag@@6BDragSlotBag@@@`, `??_7InventorySlotBag@@6BUIItemEventListener@@@`, `??_7InventorySlotBag@@6BUIUGCEventListener@@@`

## IRteWorldObject

**struct** · size unknown · bases `IUnknown` (source) · vftable unknown · source `src/ms2/client/ms2/randomtargeteffect.h:36` · status partial

flags: size-unknown

## ISocketCallBack

**class** · size 0x8 (pin) · vftable `0x142ecd238` · source `src/ms2/client/ms2/gamesocket.h:25` · status full

RTTI `ISocketCallBack` · TD `0x143a85160` · 1 RTTI vftables, 6 slots · flags: no-fields, rtti-vftables

### Vftable `0x142ecd238` · subobject +0x0 · 6 slots

COL `0x14328e040` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14126b060` | `ISocketCallBack::vfunc_0` | - |
| 1 | `0x14126b080` | `ISocketCallBack::vfunc_1` | - |
| 2 | `0x14126b0b0` | `ISocketCallBack::vfunc_2` | - |
| 3 | `0x14126b0c0` | `ISocketCallBack::vfunc_3` | - |
| 4 | `0x14126b0a0` | `ISocketCallBack::vfunc_4` | - |
| 5 | `0x14126b070` | `ISocketCallBack::OnClose` | - |

Vftable symbol(s): `??_7ISocketCallBack@@6B@`

## It

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/itemugcmesh.cpp:1444` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `p` |  |

## ItemBreakSlot

**class** · size 0x90 (pin) · bases `MS2DragSlot` (source) · vftable `0x142f0f280` (base subobject) · source `src/ms2/client/ms2/itembreakslot.h:15` · status full

RTTI `ItemBreakSlot` · TD `0x143a8a580` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x141410210` | `virtual int vfunc_0(void*`<br>`p)` |
| 1 | own | `~ItemBreakSlot` | `0x141410540` | `virtual ~ItemBreakSlot()`<br>`= default` |
| 8 | own | `vfunc_8` | `0x141410370` | `virtual int vfunc_8(void*`<br>`p)` |
| 14 | own | `vfunc_14` | `0x141410070` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x141410130` | `virtual int vfunc_15()` |
| 18 | own | `vfunc_18` | `0x14140ff80` | `virtual int vfunc_18(void*`<br>`p)` |
| 25 | own | `vfunc_25` | `0x1414101c0` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142f0f280` · subobject +0x0 · 26 slots

COL `0x1432992e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141410560` | `ItemBreakSlot::~ItemBreakSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1414105c0` | `ItemBreakSlot::GetClassDesc` | - |
| 3 | `0x141410630` | `ItemBreakSlot::TypeCast` | - |
| 4 | `0x141410680` | `ItemBreakSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x141410370` | `ItemBreakSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x141410070` | `ItemBreakSlot::vfunc_14` | yes |
| 15 | `0x141410130` | `ItemBreakSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x14140ff80` | `ItemBreakSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x1414101c0` | `ItemBreakSlot::vfunc_25` | yes |

### Vftable `0x142f0f358` · subobject +0x78 · 1 slots

COL `0x143299388` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141410210` | `ItemBreakSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7ItemBreakSlot@@6BBindData@NotifyContext@@@`, `??_7ItemBreakSlot@@6BITooltip@@@`

## ItemBreakSlotBag

**class** · size 0x88 (pin) · bases `DragSlotBag` (source) · vftable `0x142f0f448` · source `src/ms2/client/ms2/itembreakslot.h:37` · status full

RTTI `ItemBreakSlotBag` · TD `0x143a8a5a8` · 1 RTTI vftables, 17 slots · 16 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemBreakSlotBag` | `0x141410820` | `virtual`<br>`~ItemBreakSlotBag()` |
| 15 | own | `vfunc_15` | `0x141410850` | `virtual CString`<br>`vfunc_15(int nIndex)` |
| 16 | own | `vfunc_16` | `0x1414108a0` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)` |

### Vftable `0x142f0f448` · subobject +0x0 · 17 slots

COL `0x1432993b0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141410a40` | `ItemBreakSlotBag::~ItemBreakSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141410aa0` | `ItemBreakSlotBag::GetClassDesc` | - |
| 3 | `0x141410b10` | `ItemBreakSlotBag::TypeCast` | - |
| 4 | `0x141410b60` | `ItemBreakSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x141410850` | `ItemBreakSlotBag::vfunc_15` | yes |
| 16 | `0x1414108a0` | `ItemBreakSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7ItemBreakSlotBag@@6B@`

## ItemEnchantSlotBag

**class** · size 0xa8 (pin) · bases `DragSlotBag` (source) · vftable `0x142f0fb28` · source `src/ms2/client/ms2/iteminfoslot.h:94` · status full

RTTI `ItemEnchantSlotBag` · TD `0x143a8a5d0` · 1 RTTI vftables, 17 slots · 16 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `ATL::CAtlArray<unsigned __int64>` | `m_uids` | uids of the items shown |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemEnchantSlotBag` | `0x141414f20` | `virtual`<br>`~ItemEnchantSlotBag()` |
| 15 | own | `vfunc_15` | `0x141414f80` | `virtual CString`<br>`vfunc_15(int nIndex)` |
| 16 | own | `vfunc_16` | `0x141414fd0` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)` |

### Vftable `0x142f0fb28` · subobject +0x0 · 17 slots

COL `0x143299470` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141415220` | `ItemEnchantSlotBag::~ItemEnchantSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141415280` | `ItemEnchantSlotBag::GetClassDesc` | - |
| 3 | `0x1414152f0` | `ItemEnchantSlotBag::TypeCast` | - |
| 4 | `0x141415340` | `ItemEnchantSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x141414f80` | `ItemEnchantSlotBag::vfunc_15` | yes |
| 16 | `0x141414fd0` | `ItemEnchantSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7ItemEnchantSlotBag@@6B@`

## ItemExchangeSlot

**class** · size 0xa8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142de00f0` (base subobject) · source `src/ms2/client/ms2/itemexchangeslot.h:15` · status partial

RTTI `id` · TD `0x143a6e098` · 2 RTTI vftables, 27 slots · flags: vtable-base-only, rtti-vftables

> // 0xa8 bytes, RTTI id 0x06200077, ITooltip @+0x78.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `__int64` | `m_nTarget` |  |
| +0x98 | `MS2Ptr<CItem>` | `m_spItem` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140b6cbc0` | `virtual int vfunc_0(`<br>`void* p)` |
| 1 | own | `~ItemExchangeSlot` | `0x140b6ced0` | `virtual`<br>`~ItemExchangeSlot() =`<br>`default` |
| 8 | own | `vfunc_8` | `0x140b6cce0` | `virtual int vfunc_8(`<br>`void* p)` |
| 14 | own | `vfunc_14` | `0x140b6caf0` | `virtual int vfunc_14()` |
| 17 | own | `vfunc_17` | `0x140b6c970` | `virtual int vfunc_17()` |
| 18 | own | `vfunc_18` | `0x140b6c9e0` | `virtual int vfunc_18(`<br>`void* p)` |
| 25 | own | `vfunc_25` | `0x140b6cb20` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142de00f0` · subobject +0x0 · 26 slots

COL `0x1432619d8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b6cf00` | `ItemExchangeSlot::~ItemExchangeSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140b6cf60` | `ItemExchangeSlot::GetClassDesc` | - |
| 3 | `0x140b6cfd0` | `ItemExchangeSlot::TypeCast` | - |
| 4 | `0x140b6d020` | `ItemExchangeSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140b6cce0` | `ItemExchangeSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x140b6caf0` | `ItemExchangeSlot::vfunc_14` | yes |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x140b6c970` | `ItemExchangeSlot::vfunc_17` | yes |
| 18 | `0x140b6c9e0` | `ItemExchangeSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140b6cb20` | `ItemExchangeSlot::vfunc_25` | yes |

### Vftable `0x142de01c8` · subobject +0x78 · 1 slots

COL `0x143261a80` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b6cbc0` | `ItemExchangeSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7ItemExchangeSlot@@6BBindData@NotifyContext@@@`, `??_7ItemExchangeSlot@@6BITooltip@@@`

## ItemInfoSlot

**class** · size 0xe8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142f0fea8` (base subobject) · source `src/ms2/client/ms2/iteminfoslot.h:27` · status full

RTTI `ItemInfoSlot` · TD `0x143a755b8` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `int` | `m_nItemId` | template id of the item (0 if<br>empty) |
| +0x98 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0xa8 | `int` | `m_nIconType` |  |
| +0xac | `int` | `m_nFlags` |  |
| +0xb0 | `CString` | `m_strCount` | count text |
| +0xb8 | `CString` | `m_strSlotText` |  |
| +0xc0 | `CStringW` | `m_strTip` | text tooltip of an empty slot |
| +0xc8 | `int` | `m_nTipArg` |  |
| +0xd0 | `ItemInfoSlotSlotFn` | `m_fnSlot` |  |
| +0xd8 | `ItemInfoSlotTipFn` | `m_fnTip` |  |
| +0xe0 | `ItemInfoSlotCanFn` | `m_fnCan` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x141415c90` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~ItemInfoSlot` | `0x1414159a0` | `virtual ~ItemInfoSlot()` |
| 8 | own | `vfunc_8` | `0x141416380` | `virtual int vfunc_8(void* p)` |
| 11 | own | `vfunc_11` | `0x141415c20` | `virtual int vfunc_11()` |
| 15 | own | `vfunc_15` | `0x141415a70` | `virtual int vfunc_15()` |
| 18 | own | `vfunc_18` | `0x141415c50` | `virtual int vfunc_18(void*`<br>`p)` |
| 25 | own | `vfunc_25` | `0x141415b60` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142f0fea8` · subobject +0x0 · 26 slots

COL `0x143299508` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141416b20` | `ItemInfoSlot::~ItemInfoSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141416b80` | `ItemInfoSlot::GetClassDesc` | - |
| 3 | `0x141416b90` | `ItemInfoSlot::TypeCast` | - |
| 4 | `0x141416be0` | `ItemInfoSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x141416380` | `ItemInfoSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x141415c20` | `ItemInfoSlot::vfunc_11` | yes |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x1422cc530` | `DragSlot::vfunc_14` | - |
| 15 | `0x141415a70` | `ItemInfoSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x141415c50` | `ItemInfoSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x141415b60` | `ItemInfoSlot::vfunc_25` | yes |

### Vftable `0x142f0ff80` · subobject +0x78 · 1 slots

COL `0x143299530` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141415c90` | `ItemInfoSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7ItemInfoSlot@@6BBindData@NotifyContext@@@`, `??_7ItemInfoSlot@@6BITooltip@@@`

*Nested types:* `CreateParam`

## ItemLockSlot

**class** · size 0xa0 (pin) · bases `MS2DragSlot` (source) · vftable `0x142e2b370` (base subobject) · source `src/ms2/client/ms2/itemlockslot.h:15` · status full

RTTI `ItemLockSlot` · TD `0x143a75ce8` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `MS2Ptr<CItem>` | `m_spItem` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140d41b90` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~ItemLockSlot` | `0x140d41eb0` | `virtual ~ItemLockSlot() =`<br>`default` |
| 8 | own | `vfunc_8` | `0x140d41cf0` | `virtual int vfunc_8(void* p)` |
| 14 | own | `vfunc_14` | `0x140d41a60` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x140d41ad0` | `virtual int vfunc_15()` |
| 18 | own | `vfunc_18` | `0x140d41990` | `virtual int vfunc_18(void*`<br>`p)` |
| 25 | own | `vfunc_25` | `0x140d41b40` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142e2b370` · subobject +0x0 · 26 slots

COL `0x14326f510` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d41ee0` | `ItemLockSlot::~ItemLockSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140d41f40` | `ItemLockSlot::GetClassDesc` | - |
| 3 | `0x140d41fb0` | `ItemLockSlot::TypeCast` | - |
| 4 | `0x140d42000` | `ItemLockSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140d41cf0` | `ItemLockSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x140d41a60` | `ItemLockSlot::vfunc_14` | yes |
| 15 | `0x140d41ad0` | `ItemLockSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x140d41990` | `ItemLockSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140d41b40` | `ItemLockSlot::vfunc_25` | yes |

### Vftable `0x142e2b448` · subobject +0x78 · 1 slots

COL `0x14326f5b8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d41b90` | `ItemLockSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7ItemLockSlot@@6BBindData@NotifyContext@@@`, `??_7ItemLockSlot@@6BITooltip@@@`

## ItemLockSlotBag

**class** · size 0x88 (pin) · bases `DragSlotBag` (source) · vftable `0x142e2b538` · source `src/ms2/client/ms2/itemlockslot.h:42` · status full

RTTI `ItemLockSlotBag` · TD `0x143a75d10` · 1 RTTI vftables, 17 slots · 16 recovered slots · flags: no-fields, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemLockSlotBag` | `0x140d421a0` | `virtual ~ItemLockSlotBag(`<br>`)` |
| 15 | own | `vfunc_15` | `0x140d421d0` | `virtual CString vfunc_15(`<br>`int nIndex)` |
| 16 | own | `vfunc_16` | `0x140d42220` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)` |

### Vftable `0x142e2b538` · subobject +0x0 · 17 slots

COL `0x14326f5e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d423d0` | `ItemLockSlotBag::~ItemLockSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140d42430` | `ItemLockSlotBag::GetClassDesc` | - |
| 3 | `0x140d424a0` | `ItemLockSlotBag::TypeCast` | - |
| 4 | `0x140d424f0` | `ItemLockSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x1422ccf10` | `DragSlotBag::vfunc_13` | - |
| 14 | `0x1422ccf60` | `DragSlotBag::vfunc_14` | - |
| 15 | `0x140d421d0` | `ItemLockSlotBag::vfunc_15` | yes |
| 16 | `0x140d42220` | `ItemLockSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7ItemLockSlotBag@@6B@`

## ItemOptionDebug

**class** · size 0x50 (pin) · bases `CPtred` (source) · vftable `0x142fb7ff0` · source `src/ms2/client/ms2/uiitemcreatedialog.h:78` · status full

RTTI `UIItemCreateDialog` · TD `0x143a9a540` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // uiitemcreatedialog.h - UIItemCreateDialog (RTTI .?AVUIItemCreateDialog@@, UI type 0x4e25, 0x1c8 bytes), ItemOptionDebug

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nItemId` |  |
| +0x1c | `int` | `m_nRank` |  |
| +0x20 | `ATL::CAtlList<MS2Ptr<CItemOption> >` | `m_options` |  |

### Vftable `0x142fb7ff0` · subobject +0x0 · 1 slots

COL `0x1432c2920` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1419ba280` | `ItemOptionDebug::~ItemOptionDebug` | - |

Vftable symbol(s): `??_7ItemOptionDebug@@6B@`

## ItemPreview

**class** · size 0xb8 (pin) · bases `CPtred` (source) · vftable `0x142e2b1f8` · source `src/ms2/client/ms2/itempreview.h:24` · status partial

RTTI `ItemPreview` · TD `0x143a75c60` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // itempreview.h - ItemPreview / ItemPreviewMgr (RTTI .?AVItemPreview@@ 0xb8, .?AVItemPreviewMgr@@ 0x28): the item preview of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `PC*` | `m_pPC` |  |
| +0x20 | `MS2Ptr<CItem>` | `m_spItem` | the requested item |
| +0x30 | `MS2Ptr<CItem>` | `m_spPreview` | the item shown |
| +0x40 | `std::vector<MS2Ptr<`<br>`CItem> >` | `m_items` | the items shown |
| +0x58 | `MS2Ptr<UIAvatarBase>` | `m_spAvatar` |  |
| +0x68 | `IUIAvatarEventListener*` | `m_pListener` |  |
| +0x70 | `int` | `m_nMode` | 0 one item, 1 a set of<br>items |
| +0x78 | `MS2Ptr<CItemData>` | `m_spData` | the item data shown |
| +0x88 | `MS2Ptr<CItemData>` | `m_spPackageData` | the package's own item |
| +0x98 | `ATL::CAtlArray<`<br>`MS2Ptr<CItemData> >` | `m_packageItems` | the package's items |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemPreview` | `0x140d3baf0` | `virtual ~ItemPreview()` |

### Vftable `0x142e2b1f8` · subobject +0x0 · 1 slots

COL `0x14326f398` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d41380` | `ItemPreview::~ItemPreview` | yes |

Vftable symbol(s): `??_7ItemPreview@@6B@`

## ItemPreviewCommon::CLimitCharRotate

**class** · size 0x30 (pin) · bases `CPtred` (source) · namespace `ItemPreviewCommon` · vftable `0x142fef5c0` · source `src/ms2/client/ms2/uiugcitemeditdialog.cpp:203` · status full

RTTI `CLimitCharRotate` · TD `0x143a9dda0` · 1 RTTI vftables, 1 slots · flags: unit-local-view, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `std::pair<float, float>` | `m_range` | the allowed angles<br>(normalized) |
| +0x20 | `std::pair<float, float>` | `m_limit` | the range swapped (the far<br>ends) |
| +0x28 | `bool` | `m_bLimited` | the range is narrower than a<br>turn |

### Vftable `0x142fef5c0` · subobject +0x0 · 1 slots

COL `0x1432ca7e0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141b4a030` | `CLimitCharRotate::ItemPreviewCommon::`<br>`~ItemPreviewCommon` | - |

Vftable symbol(s): `??_7CLimitCharRotate@ItemPreviewCommon@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/uiavatarbase.cpp:91`

## ItemPreviewMgr

**class** · size 0x28 (pin) · bases `TSingleton<ItemPreviewMgr>` (source) · vftable `0x142e2b218` · source `src/ms2/client/ms2/itempreview.h:84` · status partial

RTTI `ItemPreview` · TD `0x143a75c88` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // itempreview.h - ItemPreview / ItemPreviewMgr (RTTI .?AVItemPreview@@ 0xb8, .?AVItemPreviewMgr@@ 0x28): the item preview of

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TSingleton<class`<br>`ItemPreviewMgr>` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x08 | `int` | `m_nArg` |  |
| +0x0c | `int` | `m_nUnk0c` |  |
| +0x10 | `int` | `m_bHudOn` |  |
| +0x18 | `MS2Ptr<ItemPreview>` | `m_spPreview` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemPreviewMgr` | `0x140d40070` | `virtual ~ItemPreviewMgr(`<br>`)` |

### Vftable `0x142e2b218` · subobject +0x0 · 1 slots

COL `0x14326f418` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d413c0` | `ItemPreviewMgr::~ItemPreviewMgr` | yes |

Vftable symbol(s): `??_7ItemPreviewMgr@@6B@`

## ItemScrollSlot

**class** · size 0xc0 (pin) · bases `MS2DragSlot` (source) · vftable `0x142e2b770` (base subobject) · source `src/ms2/client/ms2/itemscrollslot.h:20` · status full

RTTI `ItemScrollSlot` · TD `0x143a75d38` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `unsigned __int64` | `m_nOwner` | ctor argument |
| +0x98 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0xa8 | `int` | `m_nFlags` | slot build flags (1<br>initially) |
| - | `int` | `m_pad_ac` |  |
| +0xb0 | `ItemScrollSlotDropFn` | `m_fnDrop` |  |
| +0xb8 | `ItemScrollSlotRemoveFn` | `m_fnRemove` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140d42940` | `virtual int vfunc_0(void*`<br>`p)` |
| 1 | own | `~ItemScrollSlot` | `0x140d42d80` | `virtual ~ItemScrollSlot(`<br>`) = default` |
| 8 | own | `vfunc_8` | `0x140d42a60` | `virtual int vfunc_8(void*`<br>`p)` |
| 14 | own | `vfunc_14` | `0x140d42820` | `virtual int vfunc_14()` |
| 17 | own | `vfunc_17` | `0x140d42740` | `virtual int vfunc_17()` |
| 18 | own | `vfunc_18` | `0x140d427c0` | `virtual int vfunc_18(`<br>`void* p)` |
| 25 | own | `vfunc_25` | `0x140d42850` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142e2b770` · subobject +0x0 · 26 slots

COL `0x14326f678` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d42ff0` | `ItemScrollSlot::~ItemScrollSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140d43050` | `ItemScrollSlot::GetClassDesc` | - |
| 3 | `0x140d430c0` | `ItemScrollSlot::TypeCast` | - |
| 4 | `0x140d43110` | `ItemScrollSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140d42a60` | `ItemScrollSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x140d42820` | `ItemScrollSlot::vfunc_14` | yes |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x140d42740` | `ItemScrollSlot::vfunc_17` | yes |
| 18 | `0x140d427c0` | `ItemScrollSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x1422cc6b0` | `DragSlot::vfunc_22` | - |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140d42850` | `ItemScrollSlot::vfunc_25` | yes |

### Vftable `0x142e2b848` · subobject +0x78 · 1 slots

COL `0x14326f720` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d42940` | `ItemScrollSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7ItemScrollSlot@@6BBindData@NotifyContext@@@`, `??_7ItemScrollSlot@@6BITooltip@@@`

## ItemSlotBag

**class** · size 0xa0 (pin) · bases `DragSlotBag` (source) · vftable `0x142f10eb8` · source `src/ms2/client/ms2/iteminfoslot.h:119` · status full

RTTI `ItemSlotBag` · TD `0x143a7eca0` · 1 RTTI vftables, 17 slots · 17 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `void*` | `m_pItems` | the item array handed to the<br>callback (a 0x20-byte CAtlArray<br>in the gacha dialog) |
| +0x90 | `MS2Ptr<CreateParam>` | `m_spParam` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemSlotBag` | `0x14141fb80` | `virtual ~ItemSlotBag()` |
| 13 | own | `vfunc_13` | `0x14141fbc0` | `virtual void vfunc_13(int`<br>`nIndex)` |
| 14 | own | `vfunc_14` | `0x14141fc10` | `virtual void vfunc_14(int`<br>`nIndex)` |
| 16 | own | `vfunc_16` | `0x14141fc60` | `virtual DragSlot* vfunc_16(`<br>`int nIndex)` |

### Vftable `0x142f10eb8` · subobject +0x0 · 17 slots

COL `0x143299d28` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141420570` | `ItemSlotBag::~ItemSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x1414205d0` | `ItemSlotBag::GetClassDesc` | - |
| 3 | `0x141420640` | `ItemSlotBag::TypeCast` | - |
| 4 | `0x141420690` | `ItemSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x14141fbc0` | `ItemSlotBag::vfunc_13` | yes |
| 14 | `0x14141fc10` | `ItemSlotBag::vfunc_14` | yes |
| 15 | `0x1422cd120` | `DragSlotBag::vfunc_15` | - |
| 16 | `0x14141fc60` | `ItemSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7ItemSlotBag@@6B@`

*Nested types:* `CreateParam`

## ItemSocketSystemPageBase

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142e83058` · source `src/ms2/client/ms2/itemsocketsystempagebase.h:15` · status partial

RTTI `ItemSocketSystemPageBase` · TD `0x143a720d8` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

> // ItemSocketSystemPageBase: RTTI 9-slot CPtred-derived interface.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `MS2Ptr<ASMovieClip>` | `m_root` |  |
| +0x28 | `bool` | `m_restoreInventory` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemSocketSystemPageBase` | - | `virtual`<br>`~ItemSocketSystemPageBase(`<br>`)` |
| 1 | own | `vfunc_1` | - | `virtual void vfunc_1()` |
| 2 | own | `vfunc_2` | - | `virtual void vfunc_2()` |
| 4 | own | `vfunc_4` | - | `virtual void vfunc_4(`<br>`MS2Ptr<AScript> root)` |
| 6 | own | `vfunc_6` | - | `virtual void vfunc_6()` |
| 7 | own | `vfunc_7` | - | `virtual void vfunc_7(`<br>`MS2Ptr<AScript> root)` |
| 8 | own | `vfunc_8` | - | `virtual void vfunc_8(`<br>`CInPacket* packet)` |

### Vftable `0x142e83058` · subobject +0x0 · 9 slots

COL `0x143281340` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f6ed20` | `ItemSocketSystemPageBase::`<br>`~ItemSocketSystemPageBase` | yes |
| 1 | `0x140f6c720` | `ItemSocketSystemPageBase::vfunc_1` | yes |
| 2 | `0x140f6c780` | `ItemSocketSystemPageBase::vfunc_2` | yes |
| 3 | `0x140c4e7a0` | `ItemSocketSystemPageBase::vfunc_3` | - |
| 4 | `0x140f6c810` | `ItemSocketSystemPageBase::vfunc_4` | yes |
| 5 | `0x140c4e7c0` | `ItemSocketSystemPageBase::vfunc_5` | - |
| 6 | `0x140f6c8c0` | `ItemSocketSystemPageBase::vfunc_6` | yes |
| 7 | `0x140f6c8d0` | `ItemSocketSystemPageBase::vfunc_7` | yes |
| 8 | `0x140f6c930` | `ItemSocketSystemPageBase::vfunc_8` | yes |

Vftable symbol(s): `??_7ItemSocketSystemPageBase@@6B@`

*Nested types:* `SaleParam`

## ItemSocketSystemPageGemStoneManage

**class** · size 0x150 (pin) · bases `ItemSocketSystemPageBase`, `UIItemEventListener` (source) · vftable `0x142e83a58` (base subobject) · source `src/ms2/client/ms2/itemsocketsystempagegemstonemanage.h:10` · status partial

RTTI `ItemSocketSystemPageGemStoneManage` · TD `0x143a7ef00` · 2 RTTI vftables, 44 slots · flags: vtable-base-only, offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemSocketSystemPageBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `UIItemEventListener` | 48 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `int` | `m_state` |  |
| - | `CString`<br>`m_equipmentName,`<br>`m_gemName,`<br>`m_selectedName,` | `m_socketName` |  |
| - | `MS2Ptr<CItem>` | `m_selected` |  |
| - | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_equipment` |  |
| +0x90 | `CAtlMap<__int64,`<br>`MS2Ptr<CItem>>` | `m_gemsByUid` | keyed by the item uid<br>(SetAt 0x140cd6c10 takes<br>the 64-bit key) |
| - | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_gems` |  |
| +0xf8 | `CAtlArray<MS2Ptr<`<br>`CGemStoneItem>>` | `m_sockets` |  |
| - | `MS2Ptr<`<br>`Unk_SocketPageBag>`<br>`m_equipmentControl,` | `m_gemControl` |  |
| +0x138 | `MS2Ptr<ASButton>` | `m_debugButton` |  |
| - | `int` | `m_selectedType` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemSocketSystemPageGemSt`<br>`oneManage` | - | `virtual`<br>`~ItemSocketSystemPageGemSt`<br>`oneManage()` |

### Vftable `0x142e83a58` · subobject +0x0 · 9 slots

COL `0x143281368` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f73a00` | `ItemSocketSystemPageGemStoneManage::`<br>`~ItemSocketSystemPageGemStoneManage` | yes |
| 1 | `0x140f6f2f0` | `ItemSocketSystemPageGemStoneManage::vfunc_1` | - |
| 2 | `0x140f6fdb0` | `ItemSocketSystemPageGemStoneManage::vfunc_2` | - |
| 3 | `0x140f6fe90` | `ItemSocketSystemPageGemStoneManage::vfunc_3` | - |
| 4 | `0x140f6c810` | `ItemSocketSystemPageBase::vfunc_4` | yes |
| 5 | `0x140f6fde0` | `ItemSocketSystemPageGemStoneManage::vfunc_5` | - |
| 6 | `0x140f6c8c0` | `ItemSocketSystemPageBase::vfunc_6` | yes |
| 7 | `0x140f6f320` | `ItemSocketSystemPageGemStoneManage::vfunc_7` | - |
| 8 | `0x140f6c930` | `ItemSocketSystemPageBase::vfunc_8` | yes |

### Vftable `0x142e83aa8` · subobject +0x30 · 35 slots

COL `0x143281420` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f738e8` | `ItemSocketSystemPageGemStoneManage::`<br>`~ItemSocketSystemPageGemStoneManage` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140f702b0` | `ItemSocketSystemPageGemStoneManage::`<br>`vfunc_2` | - |
| 3 | `0x140f70480` | `ItemSocketSystemPageGemStoneManage::`<br>`vfunc_3` | - |
| 4 | `0x140f70150` | `ItemSocketSystemPageGemStoneManage::`<br>`vfunc_4` | - |
| 5 | `0x140be54b0` | `UIItemEventListener::vfunc_5` | - |
| 6 | `0x140be54c0` | `UIItemEventListener::vfunc_il6` | - |
| 7 | `0x140be54e0` | `UIItemEventListener::vfunc_il7` | - |
| 8 | `0x140be54d0` | `UIItemEventListener::vfunc_il8` | - |
| 9 | `0x140be54f0` | `UIItemEventListener::vfunc_9` | - |
| 10 | `0x140be5520` | `UIItemEventListener::vfunc_10` | - |
| 11 | `0x140be5510` | `UIItemEventListener::vfunc_il11` | - |
| 12 | `0x140be5530` | `UICharacterCreateDialog::vfunc_12` | yes |
| 13 | `0x140be5500` | `UIItemEventListener::vfunc_il13` | - |
| 14 | `0x140be5570` | `UIItemEventListener::vfunc_14` | - |
| 15 | `0x140be55a0` | `UIItemEventListener::vfunc_15` | - |
| 16 | `0x140be5580` | `UIItemEventListener::vfunc_16` | - |
| 17 | `0x140be5590` | `UIItemEventListener::vfunc_17` | - |
| 18 | `0x140be5540` | `UIItemEventListener::vfunc_18` | - |
| 19 | `0x140be5560` | `UIItemEventListener::vfunc_19` | - |
| 20 | `0x140be5550` | `UIItemEventListener::vfunc_20` | - |
| 21 | `0x140be95e0` | `UIItemEventListener::vfunc_21` | - |
| 22 | `0x140be5420` | `UIItemEventListener::vfunc_22` | - |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x140be5410` | `UIItemEventListener::vfunc_24` | - |
| 25 | `0x140be5430` | `UIItemEventListener::vfunc_25` | - |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

Vftable symbol(s): `??_7ItemSocketSystemPageGemStoneManage@@6BItemSocketSystemPageBase@@@`, `??_7ItemSocketSystemPageGemStoneManage@@6BUIItemEventListener@@@`

## ItemSocketSystemPageGemstoneSwap

**class** · size 0xf8 (pin) · bases `ItemSocketSystemPageBase` (source) · vftable `0x142e08590` · source `src/ms2/client/ms2/itemsocketsystempagegemstoneswap.h:13` · status partial

RTTI `ItemSocketSystemPageGemstoneSwap` · TD `0x143a720a0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

> // ItemSocketSystemPageGemstoneSwap (RTTI): the gemstone swap page of the item socket dialog (move the gemstones of one

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemSocketSystemPageBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_sourceItems` |  |
| +0x50 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_targetItems` |  |
| +0x70 | `MS2Ptr<`<br>`Unk_SocketPageBag>` | `m_sourceControl` |  |
| +0x80 | `MS2Ptr<`<br>`Unk_SocketPageBag>` | `m_targetControl` |  |
| +0x90 | `CString m_slots0Name,` | `m_slots1Name` | , +0x98 |
| +0xa0 | `ItemSlotBinder` | `m_binder` |  |
| +0xe0 | `__int64` | `m_sourceUid` |  |
| +0xe8 | `__int64` | `m_targetUid` |  |
| +0xf0 | `int` | `m_refresh` | set by operation 9,<br>consumed by vfunc_6 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemSocketSystemPageGemstoneSwap` | `0x140c47dd0` | `virtual`<br>`~ItemSocketSystemPageGemstoneSwap(`<br>`)` |

### Vftable `0x142e08590` · subobject +0x0 · 9 slots

COL `0x143268220` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c4e6e0` | `ItemSocketSystemPageGemstoneSwap::`<br>`~ItemSocketSystemPageGemstoneSwap` | yes |
| 1 | `0x140c47e80` | `ItemSocketSystemPageGemstoneSwap::vfunc_1` | - |
| 2 | `0x140c48380` | `ItemSocketSystemPageGemstoneSwap::vfunc_2` | - |
| 3 | `0x140c48430` | `ItemSocketSystemPageGemstoneSwap::vfunc_3` | - |
| 4 | `0x140f6c810` | `ItemSocketSystemPageBase::vfunc_4` | yes |
| 5 | `0x140c483b0` | `ItemSocketSystemPageGemstoneSwap::vfunc_5` | - |
| 6 | `0x140c48820` | `ItemSocketSystemPageGemstoneSwap::vfunc_6` | - |
| 7 | `0x140c47eb0` | `ItemSocketSystemPageGemstoneSwap::vfunc_7` | - |
| 8 | `0x140f6c930` | `ItemSocketSystemPageBase::vfunc_8` | yes |

Vftable symbol(s): `??_7ItemSocketSystemPageGemstoneSwap@@6B@`

## ItemSocketSystemPageGemStoneUpgrade

**class** · size 0x158 (pin) · bases `ItemSocketSystemPageBase`, `UIItemEventListener` (source) · vftable `0x142e84b80` (base subobject) · source `src/ms2/client/ms2/itemsocketsystempagegemstoneupgrade.h:35` · status partial

RTTI `ItemSocketSystemPageGemStoneUpgrade` · TD `0x143a7f318` · 2 RTTI vftables, 44 slots · flags: vtable-base-only, rtti-vftables

> // ItemSocketSystemPageGemStoneUpgrade (RTTI): the gemstone upgrade page of the item socket dialog, and

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemSocketSystemPageBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `UIItemEventListener` | 48 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `CString` | `m_gemsName` |  |
| +0x40 | `CString` | `m_selectedName` |  |
| +0x48 | `CString` | `m_nextName` |  |
| +0x50 | `CString` | `m_ingredientsName` |  |
| +0x58 | `MS2Ptr<CItem>` | `m_selected` |  |
| +0x68 | `MS2Ptr<CItem>` | `m_next` | the upgraded gemstone<br>preview |
| +0x78 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_gems` |  |
| +0x98 | `CAtlMap<__int64,`<br>`MS2Ptr<`<br>`TGemStoneInEquip>>` | `m_equipped` | socketed gemstones by<br>gemstone uid |
| +0xe0 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_ingredients` |  |
| +0x100 | `int` | `m_state` | 1 = selected, 2 =<br>upgraded |
| +0x108 | `__int64` | `m_selectedUid` |  |
| +0x110 | `__int64` | `m_highlightUid` |  |
| +0x118 | `MS2Ptr<`<br>`Unk_SocketPageBag>` | `m_bag` |  |
| +0x128 | `MS2Ptr<ASButton>` | `m_debugAction` |  |
| +0x138 | `MS2Ptr<ASButton>` | `m_debugFill` |  |
| +0x148 | `MS2Ptr<ASButton>` | `m_debugFillUnit` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemSocketSystemPageGemSt`<br>`oneUpgrade` | - | `virtual`<br>`~ItemSocketSystemPageGemSt`<br>`oneUpgrade()` |

### Vftable `0x142e84b80` · subobject +0x0 · 9 slots

COL `0x143281798` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f7b7d0` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`~ItemSocketSystemPageGemStoneUpgrade` | yes |
| 1 | `0x140f74980` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`vfunc_1` | - |
| 2 | `0x140f75650` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`vfunc_2` | - |
| 3 | `0x140f75750` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`vfunc_3` | - |
| 4 | `0x140f6c810` | `ItemSocketSystemPageBase::vfunc_4` | yes |
| 5 | `0x140f75680` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`vfunc_5` | - |
| 6 | `0x140f6c8c0` | `ItemSocketSystemPageBase::vfunc_6` | yes |
| 7 | `0x140f749b0` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`vfunc_7` | - |
| 8 | `0x140f6c930` | `ItemSocketSystemPageBase::vfunc_8` | yes |

### Vftable `0x142e84bd0` · subobject +0x30 · 35 slots

COL `0x143281828` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f7b680` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`~ItemSocketSystemPageGemStoneUpgrade` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140f75860` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`vfunc_2` | - |
| 3 | `0x140f759e0` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`vfunc_3` | - |
| 4 | `0x140f75b60` | `ItemSocketSystemPageGemStoneUpgrade::`<br>`vfunc_4` | - |
| 5 | `0x140be54b0` | `UIItemEventListener::vfunc_5` | - |
| 6 | `0x140be54c0` | `UIItemEventListener::vfunc_il6` | - |
| 7 | `0x140be54e0` | `UIItemEventListener::vfunc_il7` | - |
| 8 | `0x140be54d0` | `UIItemEventListener::vfunc_il8` | - |
| 9 | `0x140be54f0` | `UIItemEventListener::vfunc_9` | - |
| 10 | `0x140be5520` | `UIItemEventListener::vfunc_10` | - |
| 11 | `0x140be5510` | `UIItemEventListener::vfunc_il11` | - |
| 12 | `0x140be5530` | `UICharacterCreateDialog::vfunc_12` | yes |
| 13 | `0x140be5500` | `UIItemEventListener::vfunc_il13` | - |
| 14 | `0x140be5570` | `UIItemEventListener::vfunc_14` | - |
| 15 | `0x140be55a0` | `UIItemEventListener::vfunc_15` | - |
| 16 | `0x140be5580` | `UIItemEventListener::vfunc_16` | - |
| 17 | `0x140be5590` | `UIItemEventListener::vfunc_17` | - |
| 18 | `0x140be5540` | `UIItemEventListener::vfunc_18` | - |
| 19 | `0x140be5560` | `UIItemEventListener::vfunc_19` | - |
| 20 | `0x140be5550` | `UIItemEventListener::vfunc_20` | - |
| 21 | `0x140be95e0` | `UIItemEventListener::vfunc_21` | - |
| 22 | `0x140be5420` | `UIItemEventListener::vfunc_22` | - |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x140be5410` | `UIItemEventListener::vfunc_24` | - |
| 25 | `0x140be5430` | `UIItemEventListener::vfunc_25` | - |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

Vftable symbol(s): `??_7ItemSocketSystemPageGemStoneUpgrade@@6BItemSocketSystemPageBase@@@`, `??_7ItemSocketSystemPageGemStoneUpgrade@@6BUIItemEventListener@@@`

## ItemSocketSystemPageSocketTransfer

**class** · size 0x130 (pin) · bases `ItemSocketSystemPageBase` (source) · vftable `0x142e093c0` · source `src/ms2/client/ms2/itemsocketsystempagesockettransfer.h:14` · status partial

RTTI `ItemSocketSystemPageSocketTransfer` · TD `0x143a722a0` · 1 RTTI vftables, 9 slots · flags: rtti-vftables

> // ItemSocketSystemPageSocketTransfer (RTTI): the socket transfer page of the item socket dialog (move the socketed

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemSocketSystemPageBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `int` | `m_state` | 0 none, 1 source<br>picked, 2 done |
| +0x38 | `CString m_sourceName,`<br>`m_targetName,`<br>`m_ingredientName,`<br>`m_slots0Name,` | `m_slots1Name` | ..+0x58 |
| +0x60 | `MS2Ptr<CItem>` | `m_source` |  |
| +0x70 | `MS2Ptr<CItem>` | `m_target` |  |
| +0x80 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_ingredients` |  |
| +0xa0 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_sourceItems` |  |
| +0xc0 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_targetItems` |  |
| +0xe0 | `__int64` | `m_sourceUid` |  |
| +0xe8 | `__int64` | `m_highlightUid` |  |
| +0xf0 | `MS2Ptr<`<br>`Unk_SocketPageBag>`<br>`m_sourceControl,` | `m_targetControl` | , +0x100 |
| +0x110 | `MS2Ptr<ASButton>`<br>`m_debugButton,` | `m_debugFillButton` | , +0x120 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemSocketSystemPageSo`<br>`cketTransfer` | `0x140c501a0` | `virtual`<br>`~ItemSocketSystemPageSo`<br>`cketTransfer()` |

### Vftable `0x142e093c0` · subobject +0x0 · 9 slots

COL `0x143268480` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140c54a80` | `ItemSocketSystemPageSocketTransfer::`<br>`~ItemSocketSystemPageSocketTransfer` | yes |
| 1 | `0x140c50300` | `ItemSocketSystemPageSocketTransfer::vfunc_1` | - |
| 2 | `0x140c50d20` | `ItemSocketSystemPageSocketTransfer::vfunc_2` | - |
| 3 | `0x140c50e00` | `ItemSocketSystemPageSocketTransfer::vfunc_3` | - |
| 4 | `0x140f6c810` | `ItemSocketSystemPageBase::vfunc_4` | yes |
| 5 | `0x140c50d50` | `ItemSocketSystemPageSocketTransfer::vfunc_5` | - |
| 6 | `0x140f6c8c0` | `ItemSocketSystemPageBase::vfunc_6` | yes |
| 7 | `0x140c50330` | `ItemSocketSystemPageSocketTransfer::vfunc_7` | - |
| 8 | `0x140f6c930` | `ItemSocketSystemPageBase::vfunc_8` | yes |

Vftable symbol(s): `??_7ItemSocketSystemPageSocketTransfer@@6B@`

## ItemSocketSystemPageSocketUnlock

**class** · size 0x138 (pin) · bases `ItemSocketSystemPageBase`, `UIItemEventListener` (source) · vftable `0x142e85fa0` (base subobject) · source `src/ms2/client/ms2/itemsocketsystempagesocketunlock.h:15` · status partial

RTTI `ItemSocketSystemPageSocketUnlock` · TD `0x143a7f5f0` · 2 RTTI vftables, 44 slots · flags: vtable-base-only, rtti-vftables

> // ItemSocketSystemPageSocketUnlock (RTTI): the socket unlock page of the item socket dialog (open more sockets of an

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ItemSocketSystemPageBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |
| 3 | `UIItemEventListener` | 48 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x38 | `int` | `m_state` | 0 none, 1 item picked,<br>2 done |
| +0x40 | `CString`<br>`m_selectedName,`<br>`m_ingredientSlotName,`<br>`m_ingredientName,`<br>`m_slots0Name,` | `m_slots1Name` | ..+0x60 |
| +0x68 | `MS2Ptr<CItem>` | `m_selected` |  |
| +0x78 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_ingredients` |  |
| +0x98 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_sourceItems` |  |
| +0xb8 | `CAtlArray<MS2Ptr<`<br>`CItem>>` | `m_ingredientEquips` |  |
| +0xd8 | `__int64` | `m_selectedUid` |  |
| +0xe0 | `__int64` | `m_highlightUid` |  |
| +0xe8 | `MS2Ptr<`<br>`Unk_SocketPageBag>`<br>`m_sourceControl,` | `m_ingredientControl` | , +0xf8 |
| +0x108 | `MS2Ptr<ASButton>`<br>`m_actionButton,`<br>`m_debugButton,` | `m_debugFillButton` | , +0x118, +0x128 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~ItemSocketSystemPageSocketUnlock` | `0x140f7d280` | `virtual`<br>`~ItemSocketSystemPageSocketUnlock(`<br>`)` |

### Vftable `0x142e85fa0` · subobject +0x0 · 9 slots

COL `0x143281bf8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f83d30` | `ItemSocketSystemPageSocketUnlock::`<br>`~ItemSocketSystemPageSocketUnlock` | yes |
| 1 | `0x140f7d400` | `ItemSocketSystemPageSocketUnlock::vfunc_1` | - |
| 2 | `0x140f7e340` | `ItemSocketSystemPageSocketUnlock::vfunc_2` | - |
| 3 | `0x140f7e440` | `ItemSocketSystemPageSocketUnlock::vfunc_3` | - |
| 4 | `0x140f6c810` | `ItemSocketSystemPageBase::vfunc_4` | yes |
| 5 | `0x140f7e370` | `ItemSocketSystemPageSocketUnlock::vfunc_5` | - |
| 6 | `0x140f6c8c0` | `ItemSocketSystemPageBase::vfunc_6` | yes |
| 7 | `0x140f7d430` | `ItemSocketSystemPageSocketUnlock::vfunc_7` | - |
| 8 | `0x140f6c930` | `ItemSocketSystemPageBase::vfunc_8` | yes |

### Vftable `0x142e85ff0` · subobject +0x30 · 35 slots

COL `0x143281c88` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140f83ca0` | `ItemSocketSystemPageSocketUnlock::`<br>`~ItemSocketSystemPageSocketUnlock` | yes |
| 1 | `0x1419cad60` | `UIItemEventListener::vfunc_il1` | yes |
| 2 | `0x140be5490` | `UIItemEventListener::vfunc_2` | - |
| 3 | `0x140f7e690` | `ItemSocketSystemPageSocketUnlock::vfunc_3` | - |
| 4 | `0x140be54a0` | `UIItemEventListener::vfunc_4` | - |
| 5 | `0x140be54b0` | `UIItemEventListener::vfunc_5` | - |
| 6 | `0x140be54c0` | `UIItemEventListener::vfunc_il6` | - |
| 7 | `0x140be54e0` | `UIItemEventListener::vfunc_il7` | - |
| 8 | `0x140be54d0` | `UIItemEventListener::vfunc_il8` | - |
| 9 | `0x140be54f0` | `UIItemEventListener::vfunc_9` | - |
| 10 | `0x140be5520` | `UIItemEventListener::vfunc_10` | - |
| 11 | `0x140be5510` | `UIItemEventListener::vfunc_il11` | - |
| 12 | `0x140be5530` | `UICharacterCreateDialog::vfunc_12` | yes |
| 13 | `0x140be5500` | `UIItemEventListener::vfunc_il13` | - |
| 14 | `0x140be5570` | `UIItemEventListener::vfunc_14` | - |
| 15 | `0x140be55a0` | `UIItemEventListener::vfunc_15` | - |
| 16 | `0x140be5580` | `UIItemEventListener::vfunc_16` | - |
| 17 | `0x140be5590` | `UIItemEventListener::vfunc_17` | - |
| 18 | `0x140be5540` | `UIItemEventListener::vfunc_18` | - |
| 19 | `0x140be5560` | `UIItemEventListener::vfunc_19` | - |
| 20 | `0x140be5550` | `UIItemEventListener::vfunc_20` | - |
| 21 | `0x140be95e0` | `UIItemEventListener::vfunc_21` | - |
| 22 | `0x140be5420` | `UIItemEventListener::vfunc_22` | - |
| 23 | `0x140be5440` | `UIItemEventListener::vfunc_23` | - |
| 24 | `0x140be5410` | `UIItemEventListener::vfunc_24` | - |
| 25 | `0x140be5430` | `UIItemEventListener::vfunc_25` | - |
| 26 | `0x140be53e0` | `UIItemEventListener::vfunc_26` | - |
| 27 | `0x140be53f0` | `UIItemEventListener::vfunc_27` | - |
| 28 | `0x140be53d0` | `UIItemEventListener::vfunc_28` | - |
| 29 | `0x140be53c0` | `UIItemEventListener::vfunc_29` | - |
| 30 | `0x140be5480` | `UIItemEventListener::vfunc_30` | - |
| 31 | `0x140be5470` | `UIItemEventListener::vfunc_31` | - |
| 32 | `0x140be5450` | `UIItemEventListener::vfunc_32` | - |
| 33 | `0x140be53b0` | `UIItemEventListener::vfunc_33` | - |
| 34 | `0x140be5400` | `UIItemEventListener::vfunc_34` | - |

Vftable symbol(s): `??_7ItemSocketSystemPageSocketUnlock@@6BItemSocketSystemPageBase@@@`, `??_7ItemSocketSystemPageSocketUnlock@@6BUIItemEventListener@@@`

## IUIAvatarEventListener

**class** · size 0x8 (pin) · vftable `0x142e17a78` · source `src/ms2/client/ms2/uiskillpreviewdialog.h:5` · status partial

RTTI `IUIAvatarEventListener` · TD `0x143a73b58` · 1 RTTI vftables, 4 slots · flags: no-fields, rtti-vftables

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_o178_0` | - | `virtual int vfunc_o178_0(void*)` |
| 1 | own | `vfunc_o178_1` | - | `virtual int vfunc_o178_1(void*)` |
| 2 | own | `vfunc_o178_2` | - | `virtual int vfunc_o178_2(void*)` |
| 3 | own | `vfunc_o178_3` | - | `virtual int vfunc_o178_3(void*)` |

### Vftable `0x142e17a78` · subobject +0x0 · 4 slots

COL `0x14326b5d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140cb1800` | `IUIAvatarEventListener::vfunc_o178_0` | yes |
| 1 | `0x140cb1830` | `IUIAvatarEventListener::vfunc_o178_1` | yes |
| 2 | `0x140cb1810` | `IUIAvatarEventListener::vfunc_o178_2` | yes |
| 3 | `0x140cb1820` | `IUIAvatarEventListener::vfunc_o178_3` | yes |

Vftable symbol(s): `??_7IUIAvatarEventListener@@6B@`

## JobSystemCli

**class** · size 0xb8 (pin) · bases `JobSystem` (source) · vftable `0x142dcb368` · source `src/ms2/client/ms2/jobsystemcli.h:11` · status partial

RTTI `JobSystemCli` · TD `0x143a6b030` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

> // jobsystemcli.h - JobSystemCli (RTTI .?AVJobSystemCli@@, 0xb8 bytes, base JobSystem): the client side of the job skill

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `JobSystem` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0xb0 | `PCBase*` | `m_pOwner` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x140a6d910` | `virtual MS2Ptr<SkillLevelData>`<br>`vfunc_1(unsigned nSkillId)` |
| 2 | own | `vfunc_2` | `0x140a6da90` | `virtual bool vfunc_2(unsigned`<br>`nSkillId)` |
| 3 | own | `vfunc_3` | `0x140a6de30` | `virtual void vfunc_3(int`<br>`nJobGroup, unsigned nSkillId,`<br>`unsigned short nLevel)` |
| 4 | own | `vfunc_4` | `0x140a6de80` | `virtual void vfunc_4(unsigned`<br>`short nLevel)` |
| 5 | own | `vfunc_5` | `0x140a6dec0` | `virtual unsigned short vfunc_5(`<br>`unsigned nSkillId)` |
| 7 | own | `vfunc_7` | `0x140a6e0a0` | `virtual void vfunc_7(CByteBuffer&`<br>`buf)` |

### Vftable `0x142dcb368` · subobject +0x0 · 8 slots

COL `0x14325a708` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a6e6d0` | `JobSystemCli::~JobSystemCli` | - |
| 1 | `0x140a6d910` | `JobSystemCli::vfunc_1` | yes |
| 2 | `0x140a6da90` | `JobSystemCli::vfunc_2` | yes |
| 3 | `0x140a6de30` | `JobSystemCli::vfunc_3` | yes |
| 4 | `0x140a6de80` | `JobSystemCli::vfunc_4` | yes |
| 5 | `0x140a6dec0` | `JobSystemCli::vfunc_5` | yes |
| 6 | `0x140638cb0` | `JobSystem::vfunc_6` | yes |
| 7 | `0x140a6e0a0` | `JobSystemCli::vfunc_7` | yes |

Vftable symbol(s): `??_7JobSystemCli@@6B@`

*Nested types:* `Request`

## LapenshardSlot

**class** · size 0xa8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142dcb770` (base subobject) · source `src/ms2/client/ms2/lapenshardslot.h:16` · status full

RTTI `LapenshardSlot` · TD `0x143a6b088` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0xa0 | `int` | `m_nSlot` |  |
| +0xa4 | `int` | `m_nKind` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x140a6f9e0` | `virtual int vfunc_0(void*`<br>`p)` |
| 1 | own | `~LapenshardSlot` | `0x140a70010` | `virtual ~LapenshardSlot(`<br>`) = default` |
| 8 | own | `vfunc_8` | `0x140a6fc00` | `virtual int vfunc_8(void*`<br>`p)` |
| 14 | own | `vfunc_14` | `0x140a6ee30` | `virtual int vfunc_14()` |
| 17 | own | `vfunc_17` | `0x140a6ea20` | `virtual int vfunc_17()` |
| 18 | own | `vfunc_18` | `0x140a6ea50` | `virtual int vfunc_18(`<br>`void* p)` |
| 20 | own | `vfunc_20` | `0x140a6f1b0` | `virtual int vfunc_20()` |
| 21 | own | `vfunc_21` | `0x140a6f390` | `virtual int vfunc_21()` |
| 22 | own | `vfunc_22` | `0x140a6f570` | `virtual CStringW vfunc_22(`<br>`)` |
| 25 | own | `vfunc_25` | `0x140a6f610` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142dcb770` · subobject +0x0 · 26 slots

COL `0x14325a790` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a70040` | `LapenshardSlot::~LapenshardSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a700a0` | `LapenshardSlot::GetClassDesc` | - |
| 3 | `0x140a70130` | `LapenshardSlot::TypeCast` | - |
| 4 | `0x140a70180` | `LapenshardSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x140a6fc00` | `LapenshardSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1422cc460` | `DragSlot::vfunc_11` | - |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x140a6ee30` | `LapenshardSlot::vfunc_14` | yes |
| 15 | `0x1422cc560` | `DragSlot::vfunc_15` | - |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x140a6ea20` | `LapenshardSlot::vfunc_17` | yes |
| 18 | `0x140a6ea50` | `LapenshardSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x140a6f1b0` | `LapenshardSlot::vfunc_20` | yes |
| 21 | `0x140a6f390` | `LapenshardSlot::vfunc_21` | yes |
| 22 | `0x140a6f570` | `LapenshardSlot::vfunc_22` | yes |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x140a6f610` | `LapenshardSlot::vfunc_25` | yes |

### Vftable `0x142dcb848` · subobject +0x78 · 1 slots

COL `0x14325a838` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a6f9e0` | `LapenshardSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7LapenshardSlot@@6BBindData@NotifyContext@@@`, `??_7LapenshardSlot@@6BITooltip@@@`

## LapenshardSlotBag

**class** · size 0xf8 (pin) · bases `DragSlotBag` (source) · vftable `0x142dcba58` · source `src/ms2/client/ms2/lapenshardslotbag.h:19` · status full

RTTI `LapenshardSlotBag` · TD `0x143a6b0b0` · 1 RTTI vftables, 17 slots · 17 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `DragSlotBag` | 0 | -1 | 0 | 3 | 64 | yes |
| 2 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 3 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 4 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x88 | `ATL::CAtlArray<MS2Ptr<`<br>`CItem> >` | `m_items` | the items shown (item list<br>mode) |
| +0xa8 | `ATL::CAtlMap<unsigned,`<br>`Unk_LapenEquipSlot>` | `m_equipSlots` | index -> lapenshard slot<br>number (equip slot mode) |
| +0xf0 | `int` | `m_bEquipMode` | 1: the six equip slots, 0:<br>the item list |
| +0xf4 | `int` | `m_nKind` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LapenshardSlotBag` | `0x140a706d0` | `virtual`<br>`~LapenshardSlotBag()` |
| 13 | own | `vfunc_13` | `0x140a70a80` | `virtual void vfunc_13(`<br>`int nIndex)` |
| 14 | own | `vfunc_14` | `0x140a70ad0` | `virtual void vfunc_14(`<br>`int nIndex)` |
| 15 | own | `vfunc_15` | `0x140a70730` | `virtual CString`<br>`vfunc_15(int nIndex)` |
| 16 | own | `vfunc_16` | `0x140a707f0` | `virtual DragSlot*`<br>`vfunc_16(int nIndex)` |

### Vftable `0x142dcba58` · subobject +0x0 · 17 slots

COL `0x14325a860` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140a70d40` | `LapenshardSlotBag::~LapenshardSlotBag` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x140a71080` | `LapenshardSlotBag::GetClassDesc` | - |
| 3 | `0x140a71cf0` | `LapenshardSlotBag::TypeCast` | - |
| 4 | `0x140a71d40` | `LapenshardSlotBag::TypeCast` | - |
| 5 | `0x1422c8d60` | `NotifyContext::BindData::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422c8d90` | `NotifyContext::BindData::vfunc_7` | - |
| 8 | `0x1422c8db0` | `NotifyContext::BindData::vfunc_8` | - |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc990` | `DragSlotBag::vfunc_10` | - |
| 11 | `0x1422ccd50` | `DragSlotBag::vfunc_11` | - |
| 12 | `0x1422cce30` | `DragSlotBag::vfunc_12` | - |
| 13 | `0x140a70a80` | `LapenshardSlotBag::vfunc_13` | yes |
| 14 | `0x140a70ad0` | `LapenshardSlotBag::vfunc_14` | yes |
| 15 | `0x140a70730` | `LapenshardSlotBag::vfunc_15` | yes |
| 16 | `0x140a707f0` | `LapenshardSlotBag::vfunc_16` | yes |

Vftable symbol(s): `??_7LapenshardSlotBag@@6B@`

## Layer

**class** · size 0x18 (pin) · bases `NiObject` (source) · vftable `0x142f13990` · source `src/ms2/client/ms2/layer.h:15` · status full

RTTI `Layer` · TD `0x143a81d30` · 1 RTTI vftables, 21 slots · 21 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `unsigned int` | `m_nId` | (-1: none; the chaos light layer takes it from<br>the param's "layer") |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~Layer` | `0x141047370` | `virtual ~Layer() = default` |
| 18 | own | `vfunc_18` | - | `virtual NiAVObject* vfunc_18() =`<br>`0` |
| 19 | own | `vfunc_19` | `0x1414435a0` | `virtual void vfunc_19()` |
| 20 | own | `vfunc_20` | `0x1414435b0` | `virtual void vfunc_20()` |

### Vftable `0x142f13990` · subobject +0x0 · 21 slots

COL `0x14329a528` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141446200` | `Layer::~Layer` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141047bb0` | `NiObject::GetRTTI` | - |
| 3 | `0x141d16f20` | `NiObject::CreateClone` | - |
| 4 | `0x141d171c0` | `NiObject::LoadBinary` | - |
| 5 | `0x141d171b0` | `NiObject::LinkObject` | - |
| 6 | `0x141d17310` | `NiObject::RegisterStreamables` | - |
| 7 | `0x141d17320` | `NiObject::SaveBinary` | - |
| 8 | `0x141d17150` | `NiObject::IsEqual` | - |
| 9 | `0x141d170c0` | `NiObject::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x14280ef52` | `Unk_CMISAnchorSvc::DecRefCount` | - |
| 19 | `0x1414435a0` | `Layer::vfunc_19` | yes |
| 20 | `0x1414435b0` | `Layer::vfunc_20` | yes |

Vftable symbol(s): `??_7Layer@@6B@`

## LayerEntry

**struct** · size 0x20 (pin) · vftable unknown · source `src/ms2/client/ms2/layer.h:31` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `NiPointer<NiObjectNET>` | `m_spNode` |  |
| +0x08 | `std::vector<NiPointer<Layer> >` | `m_vecLayers` |  |

## LayerManager

**class** · size 0x20 (pin) · bases `NiObject` (source) · vftable `0x142ea3318` · source `src/ms2/client/ms2/layer.h:45` · status full

RTTI `LayerManager` · TD `0x143a81ca8` · 1 RTTI vftables, 19 slots · 19 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiObject` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `std::map<NiPointer<NiObjectNET>,`<br>`LayerEntry>` | `m_mapLayers` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LayerManager` | `0x1410473c0` | `virtual ~LayerManager() =`<br>`default` |
| 18 | own | `vfunc_18` | `0x141443f80` | `virtual NiPointer<Layer>`<br>`vfunc_18(NiAVObject*`<br>`pObject)` |

### Vftable `0x142ea3318` · subobject +0x0 · 19 slots

COL `0x1432864f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141047790` | `LayerManager::~LayerManager` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141047bb0` | `NiObject::GetRTTI` | - |
| 3 | `0x141d16f20` | `NiObject::CreateClone` | - |
| 4 | `0x141d171c0` | `NiObject::LoadBinary` | - |
| 5 | `0x141d171b0` | `NiObject::LinkObject` | - |
| 6 | `0x141d17310` | `NiObject::RegisterStreamables` | - |
| 7 | `0x141d17320` | `NiObject::SaveBinary` | - |
| 8 | `0x141d17150` | `NiObject::IsEqual` | - |
| 9 | `0x141d170c0` | `NiObject::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d17250` | `NiObject::ProcessClone` | - |
| 12 | `0x141d17240` | `NiObject::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x141443f80` | `LayerManager::vfunc_18` | yes |

Vftable symbol(s): `??_7LayerManager@@6B@`

## Layout

**struct** · size unknown · vftable unknown · source `src/ms2/client/ms2/guideentity_9.cpp:217` · status partial

flags: unit-local-view, size-unknown, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `void*` | `m_unk_00` |  |
| - | `CGuideAction*` | `m_p` |  |

*Other unit-local views:* `src/ms2/client/ms2/guideentity_9.cpp:224`

## LiftCubeAction

**class** · size 0x20 (pin) · bases `ActionKeyObject` (source) · vftable `0x142db03a0` · source `src/ms2/client/ms2/actionkeyobject.h:166` · status full

RTTI `LiftCubeAction` · TD `0x143a68330` · 1 RTTI vftables, 13 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ActionKeyObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CString` | `m_str18` |  |

### Vftable `0x142db03a0` · subobject +0x0 · 13 slots

COL `0x143253050` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140966280` | `LiftCubeAction::~LiftCubeAction` | - |
| 1 | `0x1409572c0` | `LiftCubeAction::vfunc_1` | - |
| 2 | `0x140957550` | `LiftCubeAction::vfunc_2` | - |
| 3 | `0x140954ff0` | `ActionKeyObject::vfunc_3` | yes |
| 4 | `0x140955000` | `ActionKeyObject::vfunc_4` | yes |
| 5 | `0x140957720` | `LiftCubeAction::vfunc_5` | - |
| 6 | `0x140957740` | `LiftCubeAction::vfunc_6` | - |
| 7 | `0x140955090` | `ActionKeyObject::vfunc_7` | yes |
| 8 | `0x1409550e0` | `ActionKeyObject::vfunc_8` | yes |
| 9 | `0x140955130` | `ActionKeyObject::vfunc_9` | yes |
| 10 | `0x140955140` | `ActionKeyObject::vfunc_10` | yes |
| 11 | `0x140954140` | `ActionKeyObject::vfunc_11` | yes |
| 12 | `0x140955150` | `ActionKeyObject::vfunc_12` | yes |

Vftable symbol(s): `??_7LiftCubeAction@@6B@`

## LightEffectTransitionData

**class** · size 0x40 (pin) · bases `TransitionData` (source) · vftable `0x142f14508` · source `src/ms2/client/ms2/lighteffectparam.h:43` · status full

RTTI `LightEffectTransitionData` · TD `0x143a8adf8` · 1 RTTI vftables, 2 slots · 2 recovered slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `TransitionData` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x20 | `Unk_LightColor` | `m_clrDiffuse` | "diffuse" "r,g,b" 0..255 |
| +0x2c | `Unk_LightColor` | `m_clrSpecular` | "specular" |
| +0x38 | `float` | `m_fDimmer` | "dimmer" |
| +0x3c | `float` | `m_fRange` | "range" |

### Vftable `0x142f14508` · subobject +0x0 · 2 slots

COL `0x14329a718` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144b5b0` | `LightEffectTransitionData::`<br>`~LightEffectTransitionData` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7LightEffectTransitionData@@6B@`

## LightningEffect

**class** · size 0xf8 (pin) · bases `CEffect` (source) · vftable `0x142f148c0` · source `src/ms2/client/ms2/lightningeffectparam.h:43` · status full

RTTI `LightningEffect` · TD `0x143a8aea8` · 1 RTTI vftables, 13 slots · 13 recovered slots · flags: rtti-vftables

> // 0xf8 bytes. vftable 13 slots. dtor 0x14144bce0, ??_G 0x14144dd20. RTTI "LightningEffect" 0x143adc928.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffect` | 0 | -1 | 0 | 2 | 64 | yes |
| 2 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 3 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x30 | `efd::SmartPointer<`<br>`NiNode>` | `m_spRoot` | "Effect Root" EffectNode |
| +0x38 | `efd::SmartPointer<`<br>`NiNode>` | `m_sp38` | unused |
| +0x40 | `NiPointer<CMesh>` | `m_spMesh` | "LightningEffect" |
| +0x48 | `efd::SmartPointer<`<br>`NiNode>` | `m_spTarget` | node the effect follows<br>(resolved from the target<br>handle) |
| +0x50 | `float` | `m_fSpread` |  |
| +0x54 | `float` | `m_fJointLen` |  |
| +0x58 | `float` | `m_fWidth` |  |
| +0x5c | `int` | `m_nUVSets` | = 1 |
| +0x60 | `ATL::CAtlArray<Vector3>` | `m_arrPath` | centre line |
| +0x80 | `ATL::CAtlArray<Vector3>` | `m_arrLeft` | centre + width/2 * side |
| +0xa0 | `ATL::CAtlArray<Vector3>` | `m_arrRight` | centre - width/2 * side |
| +0xc0 | `bool` | `m_bSequence` | param m_bTextureSequence |
| +0xc8 | `unsigned __int64` | `m_nSequence` | last texture index |
| +0xd0 | `unsigned int` | `m_nTick` | param m_nTextureChangeTick<br>(0 = every update) |
| +0xd4 | `unsigned int` | `m_nLastTick` |  |
| +0xd8 | `ATL::CAtlArray<Vector3>`<br>`*` | `m_pPoints` | the target's point list |
| +0xe0 | `NiPointer<`<br>`NiTexturingProperty>` | `m_spTexProp` |  |
| +0xe8 | `MS2Ptr<`<br>`LightningEffectParam>` | `m_spParam` | (pointer at +0xf0) |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LightningEffect` | `0x14144bce0` | `virtual ~LightningEffect(`<br>`)` |
| 3 | own | `vfunc_3` | `0x14144bdf0` | `virtual bool vfunc_3(`<br>`const CEffectParam*`<br>`pParam, Unk_EffectTarget*`<br>`pTarget)` |
| 4 | own | `vfunc_4` | `0x14144ca70` | `virtual void vfunc_4()` |
| 7 | own | `vfunc_7` | `0x14144cb50` | `virtual void vfunc_7()` |
| 8 | own | `vfunc_8` | `0x14144cbd0` | `virtual int vfunc_8(`<br>`void* p)` |
| 9 | own | `vfunc_9` | `0x14144c9e0` | `virtual bool vfunc_9()` |
| 10 | own | `vfunc_10` | `0x14144cb80` | `virtual void vfunc_10(`<br>`bool bVisible)` |
| 12 | own | `vfunc_12` | `0x14144ddc0` | `virtual int vfunc_12()` |

### Vftable `0x142f148c0` · subobject +0x0 · 13 slots

COL `0x14329a958` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144dd20` | `LightningEffect::~LightningEffect` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14144ddd0` | `LightningEffect::GetRTTI` | - |
| 3 | `0x14144bdf0` | `LightningEffect::vfunc_3` | yes |
| 4 | `0x14144ca70` | `LightningEffect::vfunc_4` | yes |
| 5 | `0x14119f1b0` | `CEffect::vfunc_5` | yes |
| 6 | `0x14119f1d0` | `CEffect::vfunc_6` | yes |
| 7 | `0x14144cb50` | `LightningEffect::vfunc_7` | yes |
| 8 | `0x14144cbd0` | `LightningEffect::vfunc_8` | yes |
| 9 | `0x14144c9e0` | `LightningEffect::vfunc_9` | yes |
| 10 | `0x14144cb80` | `LightningEffect::vfunc_10` | yes |
| 11 | `0x14119f300` | `CEffect::vfunc_11` | yes |
| 12 | `0x14144ddc0` | `LightningEffect::vfunc_12` | yes |

Vftable symbol(s): `??_7LightningEffect@@6B@`

## LightningEffectParam

**class** · size 0xc8 (pin) · bases `CEffectParam` (source) · vftable `0x142f14878` · source `src/ms2/client/ms2/lightningeffectparam.h:19` · status partial

RTTI `LightningEffectParam` · TD `0x143a8ae78` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CEffectParam` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x48 | `ATL::CAtlArray<`<br>`CString>` | `m_arrTexture[3]` | "texturePathA/B/C":<br>textures for near /<br>mid / far (<=256,<br><=512) |
| +0xa8 | `float` | `m_fSpread` | "spread" = 1 |
| +0xac | `float` | `m_fJointLen` | "jointLen" = 32 |
| +0xb0 | `float` | `m_fWidth` | "width" = 10 |
| +0xb4 | `int` | `m_nAlphaMode` | "alphaMode": SWOOSH 0,<br>STANDARD 1, ADD 2 |
| +0xb8 | `int` | `m_nSortingMode` | "sortingMode": OFF 0,<br>INHERIT 1 |
| +0xbc | `unsigned int` | `m_nTextureChangeTick` | "textureChangeTick" |
| +0xc0 | `bool` | `m_bTextureSequence` | "textureSequence":<br>next texture in order<br>instead of random |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x14144b880` | `virtual void vfunc_1(`<br>`Unk_140165cf0* pNode)` |
| 6 | own | `vfunc_6` | `0x14144bb00` | `virtual CEffectPtr vfunc_6()` |

### Vftable `0x142f14878` · subobject +0x0 · 8 slots

COL `0x14329a8d0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144dd80` | `LightningEffectParam::~LightningEffectParam` | - |
| 1 | `0x14144b880` | `LightningEffectParam::vfunc_1` | yes |
| 2 | `0x1411a03d0` | `CEffectParam::vfunc_2` | yes |
| 3 | `0x14119e920` | `CEffectParam::vfunc_3` | yes |
| 4 | `0x14119e930` | `CEffectParam::vfunc_4` | yes |
| 5 | `0x1411a0480` | `CEffectParam::vfunc_5` | yes |
| 6 | `0x14144bb00` | `LightningEffectParam::vfunc_6` | yes |
| 7 | `0x14119e940` | `CEffectParam::vfunc_7` | yes |

Vftable symbol(s): `??_7LightningEffectParam@@6B@`

## LightUnaffectedNode

**class** · size 0x138 (pin) · bases `NiNode` (source) · vftable `0x142f149d0` · source `src/ms2/client/ms2/lightunaffectednode.h:25` · status partial

RTTI `name` · TD `0x143a83338` · 1 RTTI vftables, 42 slots · flags: offsets-incomplete, rtti-vftables

> // LightUnaffectedNode (RTTI name): an NiNode that registers itself with every dynamic light as unaffected.

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiNode` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `NiAVObject` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NiObjectNET` | 0 | -1 | 0 | 3 | 64 | - |
| 4 | `NiObject` | 0 | -1 | 0 | 2 | 64 | - |
| 5 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 6 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| static | `const NiRTTI` | `ms_RTTI` |  |
| +0x130 | `bool` | `m_bUpdateEffects` |  |
| +0x131 | `bool` | `m_bTemplate` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LightUnaffectedNode` | `0x14144e110` | `virtual`<br>`~LightUnaffectedNode(`<br>`)` |
| 2 | own | `GetRTTI` | `0x14144e2d0` | `virtual const NiRTTI*`<br>`GetRTTI() const` |
| 3 | own | `CreateClone` | `0x14144df10` | `virtual NiObject*`<br>`CreateClone(`<br>`NiCloningProcess&`<br>`kCloning)` |
| 31 | own | `UpdateEffectsDownward` | `0x14144e210` | `virtual void`<br>`UpdateEffectsDownward(`<br>`NiDynamicEffectState*`<br>`pkParentState)` |

### Vftable `0x142f149d0` · subobject +0x0 · 42 slots

COL `0x14329a9e8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14144e270` | `LightUnaffectedNode::~LightUnaffectedNode` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x14144e2d0` | `LightUnaffectedNode::GetRTTI` | yes |
| 3 | `0x14144df10` | `LightUnaffectedNode::CreateClone` | yes |
| 4 | `0x141d1aeb0` | `NiNode::LoadBinary` | - |
| 5 | `0x141d1ad80` | `NiNode::LinkObject` | - |
| 6 | `0x141d1b710` | `NiNode::RegisterStreamables` | - |
| 7 | `0x141d1b9f0` | `NiNode::SaveBinary` | - |
| 8 | `0x141d1abe0` | `NiNode::IsEqual` | - |
| 9 | `0x141d1aa90` | `NiNode::GetViewerStrings` | - |
| 10 | `0x1409801d0` | `NiObject::AddViewerStrings` | - |
| 11 | `0x141d1b080` | `NiNode::ProcessClone` | - |
| 12 | `0x141d183b0` | `NiObjectNET::PostLinkObject` | - |
| 13 | `0x141d17340` | `NiObject::StreamCanSkip` | - |
| 14 | `0x141d17090` | `NiObject::GetStreamableRTTIName` | - |
| 15 | `0x141d17070` | `NiObject::GetBlockAllocationSize` | - |
| 16 | `0x141d17080` | `NiObject::GetGroup` | - |
| 17 | `0x141d17330` | `NiObject::SetGroup` | - |
| 18 | `0x141d1c1e0` | `NiNode::UpdateControllers` | - |
| 19 | `0x141d1c550` | `NiNode::UpdateNodeBound` | - |
| 20 | `0x141d1a8e0` | `NiNode::GetObjectByName` | - |
| 21 | `0x141d1a960` | `NiNode::GetObjectByNameExcluding` | - |
| 22 | `0x141d1aa00` | `NiNode::GetObjectsByType` | - |
| 23 | `0x141d1bdb0` | `NiNode::SetSelectiveUpdateFlags` | - |
| 24 | `0x141d16150` | `NiAVObject::UpdateDownwardPass` | - |
| 25 | `0x141d1c2b0` | `NiNode::UpdateDownwardPass` | - |
| 26 | `0x141d165b0` | `NiAVObject::UpdateSelectedDownwardPass` | - |
| 27 | `0x141d1c900` | `NiNode::UpdateSelectedDownwardPass` | - |
| 28 | `0x141d16460` | `NiAVObject::UpdateRigidDownwardPass` | - |
| 29 | `0x141d1c840` | `NiNode::UpdateRigidDownwardPass` | - |
| 30 | `0x141d1c6b0` | `NiNode::UpdatePropertiesDownward` | - |
| 31 | `0x14144e210` | `LightUnaffectedNode::UpdateEffectsDownward` | yes |
| 32 | `0x141d18de0` | `NiAVObject::UpdateWorldData` | - |
| 33 | `0x141d1ca50` | `NiNode::UpdateWorldBound` | - |
| 34 | `0x141d1b010` | `NiNode::OnVisible` | - |
| 35 | `0x141d1b240` | `NiNode::PurgeRendererData` | - |
| 36 | `0x141d19de0` | `NiNode::AttachChild` | - |
| 37 | `0x141d1a590` | `NiNode::DetachChild` | - |
| 38 | `0x141d1a6b0` | `NiNode::DetachChildAt` | - |
| 39 | `0x141d1bbb0` | `NiNode::SetAt` | - |
| 40 | `0x141d1abb0` | `NiNode::GrowChildArray` | - |
| 41 | `0x141d1ca20` | `NiNode::UpdateUpwardPass` | - |

Vftable symbol(s): `??_7LightUnaffectedNode@@6B@`

## LobbyFieldTable

**class** · size 0xe0 (pin) · bases `CCacheData` (source) · vftable `0x142f60850` · source `src/ms2/client/ms2/scenestatemulti.h:26` · status partial

RTTI `LobbyFieldTable` · TD `0x143a95010` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CCacheData` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x28 | `ATL::CAtlMap<DWORD,`<br>`int>` | `m_selectMap` | jobCode -> selectMap |
| +0x70 | `ATL::CAtlArray<unsigned`<br>`int>` | `m_selectMaps` | the select maps of the<br>rows without a createMap |
| +0x90 | `ATL::CAtlMap<DWORD,`<br>`int>` | `m_createMap` | jobCode -> createMap |
| +0xd8 | `bool` | `m_bLoaded` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~LobbyFieldTable` | `0x14174d450` | `virtual ~LobbyFieldTable(`<br>`)` |

### Vftable `0x142f60850` · subobject +0x0 · 1 slots

COL `0x1432b3778` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141750750` | `LobbyFieldTable::~LobbyFieldTable` | yes |

Vftable symbol(s): `??_7LobbyFieldTable@@6B@`

## LogDialogCtx

**class** · size 0x48 (pin) · bases `CPtred` (source) · vftable `0x142f15e98` · source `src/ms2/client/ms2/logdialog.h:25` · status full

RTTI `name` · TD `0x143a8b0b0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // LogDialogCtx (RTTI name, 0x48 bytes): the in-game log viewer tool dialog (dialog template 0x8c) and one captured

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nLevel` | CLogStringCtx::m_level (1 error, 2<br>warning, 11 info, 12 debug) |
| +0x1c | `int` | `m_nCategory` | CLogStringCtx::m_category |
| +0x20 | `CStringA` | `m_strNum` | column 0: the running line number |
| +0x28 | `CStringA` | `m_strLevel` | column 1 |
| +0x30 | `CStringA` | `m_strCategory` | column 2 |
| +0x38 | `CStringA` | `m_strText` | column 3 (searched by the filter) |
| +0x40 | `CStringW` | `m_strTextW` | the original text |

### Vftable `0x142f15e98` · subobject +0x0 · 1 slots

COL `0x14329acc0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141457c70` | `LogDialogCtx::~LogDialogCtx` | - |

Vftable symbol(s): `??_7LogDialogCtx@@6B@`

## MailItemSlot

**class** · size 0xa8 (pin) · bases `MS2DragSlot` (source) · vftable `0x142f17300` (base subobject) · source `src/ms2/client/ms2/mailitemslot.h:14` · status full

RTTI `MailItemSlot` · TD `0x143a8b378` · 2 RTTI vftables, 27 slots · 26 recovered slots · flags: vtable-base-only, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `MS2DragSlot` | 0 | -1 | 0 | 5 | 64 | yes |
| 2 | `DragSlot` | 0 | -1 | 0 | 4 | 64 | - |
| 3 | `NotifyContext::`<br>`BindData` | 0 | -1 | 0 | 2 | 64 | - |
| 4 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | - |
| 5 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |
| 6 | `ITooltip` | 120 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x90 | `MS2Ptr<CItem>` | `m_spItem` |  |
| +0xa0 | `int` | `m_nValue` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `vfunc_0` | `0x1414725d0` | `virtual int vfunc_0(void* p)` |
| 1 | own | `~MailItemSlot` | `0x141472a00` | `virtual ~MailItemSlot() =`<br>`default` |
| 8 | own | `vfunc_8` | `0x1414726f0` | `virtual int vfunc_8(void* p)` |
| 11 | own | `vfunc_11` | `0x1414724d0` | `virtual int vfunc_11()` |
| 14 | own | `vfunc_14` | `0x141472510` | `virtual int vfunc_14()` |
| 15 | own | `vfunc_15` | `0x141472520` | `virtual int vfunc_15()` |
| 18 | own | `vfunc_18` | `0x1414725a0` | `virtual int vfunc_18(void*`<br>`p)` |
| 22 | own | `vfunc_22` | `0x141472920` | `virtual CStringW vfunc_22()` |
| 25 | own | `vfunc_25` | `0x141472960` | `virtual MS2Ptr<CItem>`<br>`vfunc_25()` |

### Vftable `0x142f17300` · subobject +0x0 · 26 slots

COL `0x14329b488` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141472a30` | `MailItemSlot::~MailItemSlot` | yes |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |
| 2 | `0x141472a90` | `MailItemSlot::GetClassDesc` | - |
| 3 | `0x141472b00` | `MailItemSlot::TypeCast` | - |
| 4 | `0x141472b50` | `MailItemSlot::TypeCast` | - |
| 5 | `0x1422cc4c0` | `DragSlot::vfunc_5` | - |
| 6 | `0x1422c8d70` | `NotifyContext::BindData::vfunc_6` | - |
| 7 | `0x1422cc660` | `DragSlot::vfunc_7` | - |
| 8 | `0x1414726f0` | `MailItemSlot::vfunc_8` | yes |
| 9 | `0x1422c8dd0` | `NotifyContext::BindData::vfunc_9` | - |
| 10 | `0x1422cc430` | `DragSlot::vfunc_10` | - |
| 11 | `0x1414724d0` | `MailItemSlot::vfunc_11` | yes |
| 12 | `0x1422cc490` | `DragSlot::vfunc_12` | - |
| 13 | `0x1422cc500` | `DragSlot::vfunc_13` | - |
| 14 | `0x141472510` | `MailItemSlot::vfunc_14` | yes |
| 15 | `0x141472520` | `MailItemSlot::vfunc_15` | yes |
| 16 | `0x140a7bbd0` | `MS2DragSlot::vfunc_16` | yes |
| 17 | `0x1422cc5c0` | `DragSlot::vfunc_17` | - |
| 18 | `0x1414725a0` | `MailItemSlot::vfunc_18` | yes |
| 19 | `0x140a7bcc0` | `MS2DragSlot::vfunc_19` | yes |
| 20 | `0x1422cc620` | `DragSlot::vfunc_20` | - |
| 21 | `0x1422cc640` | `DragSlot::vfunc_21` | - |
| 22 | `0x141472920` | `MailItemSlot::vfunc_22` | yes |
| 23 | `0x1422cc700` | `DragSlot::vfunc_23` | - |
| 24 | `0x1422cc720` | `DragSlot::vfunc_24` | - |
| 25 | `0x141472960` | `MailItemSlot::vfunc_25` | yes |

### Vftable `0x142f173d8` · subobject +0x78 · 1 slots

COL `0x14329b530` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414725d0` | `MailItemSlot::vfunc_0` | yes |

Vftable symbol(s): `??_7MailItemSlot@@6BBindData@NotifyContext@@@`, `??_7MailItemSlot@@6BITooltip@@@`

## MaterialSwapper

**class** · size 0x28 (pin) · bases `NiRefObject` (source) · vftable `0x142f21858` · source `src/ms2/client/ms2/ms2materialswapprocessor.h:19` · status full

RTTI `MaterialSwapper` · TD `0x143a8c890` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `MaterialSwapPredicate` | `m_pfnPredicate` |  |
| +0x18 | `NiPointer<NiMaterial>` | `m_spMaterial` |  |
| +0x20 | `bool` | `m_bEnabled` |  |

### Vftable `0x142f21858` · subobject +0x0 · 2 slots

COL `0x14329e8f0` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414d1780` | `MaterialSwapper::~MaterialSwapper` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7MaterialSwapper@@6B@`

## MenteeSearch::ResponseMenteeList

**class** · size 0x50 (pin) · bases `CPtred` (source) · namespace `MenteeSearch` · vftable `0x142de0958` · source `src/ms2/client/ms2/menteesearch.h:49` · status full

RTTI `ResponseMenteeList` · TD `0x143a6e180` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

> // CMenteeSearchWebResult (the web answer bytes) and MenteeSearch::ResponseMenteeList (the parsed mentor list), RTTI

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nResult` |  |
| +0x20 | `ATL::CRBMap<unsigned __int64,`<br>`CMentorPtr>` | `m_map` | id -> mentor |

### Vftable `0x142de0958` · subobject +0x0 · 1 slots

COL `0x143261c20` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140b6fff0` | `ResponseMenteeList::MenteeSearch::`<br>`~MenteeSearch` | - |

Vftable symbol(s): `??_7ResponseMenteeList@MenteeSearch@@6B@`

## MeratMarketShopBannerInfo

**class** · size 0x58 (pin) · bases `ShopBannerInfo` (source) · vftable `0x142ef1540` · source `src/ms2/client/ms2/shoptabinfo.h:65` · status full

RTTI `MeratMarketShopBannerInfo` · TD `0x143a86928` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

> // A merat market banner with the product it links to (RTTI MeratMarketShopBannerInfo, 0x58).

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `ShopBannerInfo` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x40 | `int` | `m_nProduct` | (-1: none) |
| +0x48 | `Unk_ShopBannerProductKey` | `m_key` |  |

### Vftable `0x142ef1540` · subobject +0x0 · 2 slots

COL `0x143292f70` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x14134afc0` | `MeratMarketShopBannerInfo::`<br>`~MeratMarketShopBannerInfo` | - |
| 1 | `0x141347dd0` | `ShopBannerInfo::vfunc_1` | yes |

Vftable symbol(s): `??_7MeratMarketShopBannerInfo@@6B@`

## MergeInfo

**struct** · size 0x50 (comment) · vftable unknown · source `src/ms2/client/ms2/charactermeshmerger.cpp:823` · status full

flags: unit-local-view, offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| - | `efd::SmartPointer<`<br>`NiSkinningMeshModifier>` | `m_spSkin` | +0 the merged modifier |
| - | `efd::map<NiMesh*,`<br>`efd::map<unsigned`<br>`char, unsigned char> >` | `m_kBoneRemap` | +8 per mesh: old bone<br>index -> merged index |
| +0x18 | `efd::vector<efd::`<br>`vector<unsigned char>`<br>`>` | `m_kBoneLists` | per bucket: merged bone<br>indices |
| +0x30 | `efd::vector<efd::map<`<br>`unsigned char, unsigned`<br>`char> >` | `m_kBucketRemap` |  |

## MessengerData::NoticeSetting

**struct** · size 0x28 (pin) · namespace `MessengerData` · vftable unknown · source `src/ms2/client/ms2/messengerdata.h:22` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nAll` | "all" |
| +0x04 | `int` | `m_nUser` | "user" |
| +0x08 | `int` | `m_nTrade` | "trade" |
| +0x0c | `int` | `m_nCommunity` | "community" |
| +0x10 | `int` | `m_nFriend` | "friend" |
| +0x14 | `int` | `m_nGuild` | "guild" |
| +0x18 | `int` | `m_nClub` | "club" |
| +0x1c | `int` | `m_nParty` | "party" |
| +0x20 | `int` | `m_nMentoring` | "mentoring" |
| +0x24 | `int` | `m_nEtc` | "etc" |

## MessengerData::PanelSetting

**class** · size 0x8c (pin) · namespace `MessengerData` · vftable unknown · source `src/ms2/client/ms2/messengerdata.h:104` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `NoticeSetting` | `m_notice` |  |
| +0x28 | `SystemSetting` | `m_system` |  |
| +0x38 | `ScreenSetting` | `m_screen` |  |
| +0x44 | `RequireSetting` | `m_require` |  |
| +0x60 | `SubjectSetting` | `m_subject` |  |

## MessengerData::ReportLog

**class** · size 0x28 (pin) · bases `CPtred` (source) · namespace `MessengerData` · vftable `0x142f18db0` · source `src/ms2/client/ms2/messengerdata.h:137` · status full

RTTI `ReportLog` · TD `0x143a8b7a0` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strName` |  |
| +0x20 | `CStringW` | `m_strMsg` |  |

### Vftable `0x142f18db0` · subobject +0x0 · 1 slots

COL `0x14329bec8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141484620` | `ReportLog::MessengerData::~MessengerData` | - |

Vftable symbol(s): `??_7ReportLog@MessengerData@@6B@`

## MessengerData::RequireSetting

**struct** · size unknown · namespace `MessengerData` · vftable unknown · source `src/ms2/client/ms2/messengerdata.h:68` · status partial

flags: size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nAll` | "all" |
| +0x04 | `int` | `m_nMeso` | "meso" |
| +0x08 | `int` | `m_nMerat` | "merat" |
| +0x0c | `int` | `m_nToken` | "token" |
| +0x10 | `int` | `m_nItem` | "item" |
| +0x14 | `int` | `m_nExperience` | "experience" |
| +0x18 | `int` | `m_nAuth` | "auth" |

## MessengerData::ScreenSetting

**struct** · size 0xc (pin) · namespace `MessengerData` · vftable unknown · source `src/ms2/client/ms2/messengerdata.h:56` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nFontSize` | "fontSize" |
| +0x04 | `int` | `m_nBackgroundAlpha` | "backgroundAlpha" |
| +0x08 | `int` | `m_nShowDamage` | "showDamage" |

## MessengerData::SubjectSetting

**struct** · size unknown · namespace `MessengerData` · vftable unknown · source `src/ms2/client/ms2/messengerdata.h:84` · status partial

flags: size-unknown

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nAll` | "all" |
| +0x04 | `int` | `m_nSuper` | "super" |
| +0x08 | `int` | `m_nWorld` | "world" |
| +0x0c | `int` | `m_nChannel` | "channel" |
| +0x10 | `int` | `m_nSocial` | "social" |
| +0x14 | `int` | `m_nParty` | "party" |
| +0x18 | `int` | `m_nGuild` | "guild" |
| +0x1c | `int` | `m_nWhisper` | "whisper" |
| +0x20 | `int` | `m_nClub` | "club" (feature 0x56) |
| +0x24 | `int` | `m_nPartyInvite` | "partyInvite" |
| +0x28 | `int` | `m_nDungeonHelp` | "dungeonHelp" (feature 0x93) |

## MessengerData::SystemSetting

**struct** · size 0x10 (pin) · namespace `MessengerData` · vftable unknown · source `src/ms2/client/ms2/messengerdata.h:42` · status full

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nAll` | "all" |
| +0x04 | `int` | `m_nEvent` | "event" |
| +0x08 | `int` | `m_nNotice` | "notice" |
| +0x0c | `int` | `m_pad_0c` | (never written) |

## MessengerData::TalkLog

**class** · size 0x28 (pin) · bases `CPtred` (source) · namespace `MessengerData` · vftable `0x142f18da0` · source `src/ms2/client/ms2/messengerdata.h:125` · status full

RTTI `TalkLog` · TD `0x143a8b770` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `CStringW` | `m_strMsg` |  |
| +0x20 | `int` | `m_nKind` |  |

### Vftable `0x142f18da0` · subobject +0x0 · 1 slots

COL `0x14329be48` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414846a0` | `TalkLog::MessengerData::~MessengerData` | - |

Vftable symbol(s): `??_7TalkLog@MessengerData@@6B@`, `??_7TalkLog@GroupMessengerData@@6B@`

## MessengerData::TalkTab

**class** · size 0xc0 (pin) · bases `CPtred` (source) · namespace `MessengerData` · vftable `0x142f18dc0` · source `src/ms2/client/ms2/messengerdata.h:148` · status partial

RTTI `TalkTab` · TD `0x143a8b740` · 1 RTTI vftables, 1 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nClose` | "close" |
| +0x1c | `int` | `m_nDetach` | "detach" |
| +0x20 | `int` | `m_nAdditive` | "additive" |
| +0x28 | `CStringW` | `m_strName` | "tabName" |
| +0x30 | `PanelSetting` | `m_panel` |  |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 0 | own | `~TalkTab` | `0x1414845f0` | `virtual ~TalkTab() = default` |

### Vftable `0x142f18dc0` · subobject +0x0 · 1 slots

COL `0x14329bdc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x1414846e0` | `TalkTab::MessengerData::~MessengerData` | - |

Vftable symbol(s): `??_7TalkTab@MessengerData@@6B@`

## MinimapViewport

**class** · size 0x90 (pin) · bases `NiRefObject` (source) · vftable `0x142f19830` · source `src/ms2/client/ms2/minimapviewport.h:34` · status full

RTTI `MinimapViewport` · TD `0x143a8b808` · 1 RTTI vftables, 2 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `NiRefObject` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `efd::MemObject` | 8 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x10 | `NiFrustum` | `m_kFrustum` | the minimap camera frustum (m_bOrtho at<br>+0x28) |
| +0x2c | `Unk_Rect4` | `m_rcImage` | <image l r t b> |
| +0x3c | `Unk_Rect4` | `m_rcScreen` | <screen l r t b> |
| +0x8c | `float` | `m_fScale` | zoom factor |

### Vftable `0x142f19830` · subobject +0x0 · 2 slots

COL `0x14329bfc8` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141486cd0` | `MinimapViewport::~MinimapViewport` | - |
| 1 | `0x141d16bf0` | `NiRefObject::DeleteThis` | - |

Vftable symbol(s): `??_7MinimapViewport@@6B@`

*Other unit-local views:* `src/ms2/client/ms2/gfxmoviebackground.cpp:220`

## MMLParser

**class** · size 0x40 (pin) · vftable unknown · source `src/ms2/client/ms2/mmltoken.h:33` · status full

flags: offsets-incomplete

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x00 | `int` | `m_nOctave` | 'O' 0..8 (4) |
| +0x04 | `int` | `m_nTempo` | 'T' 32..255 (120) |
| +0x08 | `bool` | `m_bDotted` | 'L' with a dot |
| +0x0c | `int` | `m_nVolume` | 'V' 0..15 (8) |
| +0x10 | `int` | `m_nLength` | 'L' 1..64 (4) |
| - | `int` | `m_pad_14` |  |
| +0x18 | `CString` | `m_strMml` |  |
| +0x20 | `bool` | `m_bFixedTempo` |  |
| +0x28 | `std::vector<MS2Ptr<MMLToken>`<br>`>` | `m_tokens` |  |

## MMLToken

**class** · size 0x30 (pin) · bases `CPtred` (source) · vftable `0x142e31a40` · source `src/ms2/client/ms2/mmltoken.h:14` · status full

RTTI `MMLToken` · TD `0x143a76630` · 1 RTTI vftables, 1 slots · 1 recovered slots · flags: offsets-incomplete, rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CPtred` | 0 | -1 | 0 | 0 | 64 | yes |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x18 | `int` | `m_nType` | 0 note, 1 rest, 2 control, 4 / 5 other controls |
| +0x1c | `int` | `m_nPitch` | pitch (0xc + semitone) or the control id |
| +0x20 | `int` | `m_nValue` | volume << 3 or the control value |
| - | `int` | `m_pad_24` |  |
| +0x28 | `double` | `m_dTime` | duration in ms |

### Vftable `0x142e31a40` · subobject +0x0 · 1 slots

COL `0x143270b38` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x140d80cf0` | `MMLToken::~MMLToken` | - |

Vftable symbol(s): `??_7MMLToken@@6B@`

## MonochromeEffect

**class** · size 0x58 (pin) · bases `CScreenEffectBase` (source) · vftable `0x142f19920` · source `src/ms2/client/ms2/monochromeeffectparam.h:21` · status partial

RTTI `MonochromeEffect` · TD `0x143a8b890` · 1 RTTI vftables, 8 slots · flags: rtti-vftables

**RTTI bases** (mdisp/pdisp/vdisp from the class descriptor):

| # | Base | mdisp | pdisp | vdisp | contained | attr | In source |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | `CScreenEffectBase` | 0 | -1 | 0 | 1 | 64 | yes |
| 2 | `CPtred` | 0 | -1 | 0 | 0 | 64 | - |

| Offset | Type | Name | Notes |
|---|---|---|---|
| +0x50 | `float` | `m_fSaturationMin` |  |
| +0x54 | `float` | `m_fSaturationMax` | = 1 |

| Slot | Vtable | Function | Address | Signature |
|---|---|---|---|---|
| 1 | own | `vfunc_1` | `0x141487840` | `virtual void vfunc_1()` |
| 4 | own | `vfunc_4` | `0x141487880` | `virtual void vfunc_4()` |
| 5 | own | `vfunc_5` | `0x141487a10` | `virtual int vfunc_5()` |
| 7 | own | `vfunc_7` | `0x1414878c0` | `virtual void vfunc_7(int nState,`<br>`float fAlpha)` |

### Vftable `0x142f19920` · subobject +0x0 · 8 slots

COL `0x14329c178` · cdOffset 0

| # | Target | Current name | In source |
|---:|---|---|---|
| 0 | `0x141487990` | `MonochromeEffect::~MonochromeEffect` | - |
| 1 | `0x141487840` | `MonochromeEffect::vfunc_1` | yes |
| 2 | `0x140dbd710` | `CScreenEffectBase::vfunc_2` | yes |
| 3 | `0x140dbd9c0` | `CScreenEffectBase::vfunc_3` | yes |
| 4 | `0x141487880` | `MonochromeEffect::vfunc_4` | yes |
| 5 | `0x141487a10` | `MonochromeEffect::vfunc_5` | yes |
| 6 | `0x140dbdab0` | `CScreenEffectBase::vfunc_6` | yes |
| 7 | `0x1414878c0` | `MonochromeEffect::vfunc_7` | yes |

Vftable symbol(s): `??_7MonochromeEffect@@6B@`

---
[Class Atlas](Class-Atlas) · [Class Atlas - client-ms2](Class-Atlas---client-ms2)

