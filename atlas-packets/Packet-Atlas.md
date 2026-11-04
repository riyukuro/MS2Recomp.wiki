# KMS2 packet schema atlas

Opcode table and source layout coverage for all rows in `data/names/opcodes-kms2.tsv`.

| Direction | KMS2 | GMS2 | Maple2 name | Handler | Layout | Page |
|---|---:|---:|---|---|---|---|
| server->client<br>receive | 0xd0 | 0xd2 | AaErr | CNetworkService::FUN_14153e150 | partial | [Recv Aa](Packet-Recv-Aa) |
| server->client<br>receive | 0x5e | 0x5f | Achieve | UIAchieveDialog::vfunc_28 | partial | [Recv<br>Achieve](Packet-Recv-Achieve) |
| server->client<br>receive | 0x62 | 0x64 | AdminBlock | CSceneStateGame::OnAdminBlock | partial | [Recv Admin](Packet-Recv-Admin) |
| server->client<br>receive | 0x67 | 0x69 | Admin | CSceneStateGame::OnAdmin | partial | [Recv Admin](Packet-Recv-Admin) |
| server->client<br>receive | 0x32 | 0x33 | AdventurerBar | CSceneStateGame::OnAdventurerBar | partial | [Recv<br>Adventurer](Packet-Recv-Adventurer) |
| server->client<br>receive | 0x93 | 0x95 | Ah | CCameraMode::vfunc_32 | partial | [Recv Ah](Packet-Recv-Ah) |
| server->client<br>receive | 0x8e | 0x90 | AppendMessageCommon | — | none | [Recv Append](Packet-Recv-Append) |
| server->client<br>receive | 0x8f | 0x91 | AppendMessageString | — | none | [Recv Append](Packet-Recv-Append) |
| server->client<br>receive | 0x90 | 0x92 | AppendMessageKillBoss | — | none | [Recv Append](Packet-Recv-Append) |
| server->client<br>receive | 0x91 | 0x93 | AppendClientLog | CSceneStateGame::OnAppendClientLog | partial | [Recv Append](Packet-Recv-Append) |
| server->client<br>receive | 0x92 | 0x94 | AppendMessageAssistBonus | — | none | [Recv Append](Packet-Recv-Append) |
| server->client<br>receive | 0xa4 | 0xa6 | Attendance | UIAttendGiftDialog::FUN_14102f080 | partial | [Recv<br>Attendance](Packet-Recv-Attendance) |
| server->client<br>receive | 0x45 | 0x46 | AttributePoint | CSceneStateGame::OnAttributePoint | partial | [Recv<br>Attribute](Packet-Recv-Attribute) |
| server->client<br>receive | 0xa2 | 0xa4 | AutoRevive | CSceneStateGame::OnAutoRevive | partial | [Recv Auto](Packet-Recv-Auto) |
| server->client<br>receive | 0x7f | 0x81 | BadgeEquip | CSceneStateGame::FUN_141730920 | partial | [Recv Badge](Packet-Recv-Badge) |
| server->client<br>receive | 0xb3 | 0xb5 | BannerList | CAdBannerManagerCli::OnBannerList | partial | [Recv Banner](Packet-Recv-Banner) |
| server->client<br>receive | 0x31 | 0x32 | Beauty | Customize::Equipment::SendColors | partial | [Recv Beauty](Packet-Recv-Beauty) |
| server->client<br>receive | 0x103 | 0x105 | BindItem | CSceneStateGame::OnBindItem | partial | [Recv Bind](Packet-Recv-Bind) |
| server->client<br>receive | 0x111 | 0x113 | BirthdayCard | CSceneStateGame::OnBirthdayCard | partial | [Recv<br>Birthday](Packet-Recv-Birthday) |
| server->client<br>receive | 0x98 | 0x9a | BlackMarket | CBlackMarketMan::OnBlackMarket | partial | [Recv Black](Packet-Recv-Black) |
| server->client<br>receive | 0x7c | 0x7e | BonusGame | CRouletteCinematicComponent::vfunc_2 | partial | [Recv Bonus](Packet-Recv-Bonus) |
| server->client<br>receive | 0xc0 | 0xc2 | BossRanking | — | none | [Recv Boss](Packet-Recv-Boss) |
| server->client<br>receive | 0x4f | 0x50 | Breakable | CSceneStateGame::FUN_1417212d0 | partial | [Recv<br>Breakable](Packet-Recv-Breakable) |
| server->client<br>receive | 0x61 | 0x63 | Buddy | CSceneStateGame::OnBuddy | partial | [Recv Buddy](Packet-Recv-Buddy) |
| server->client<br>receive | 0x10d | 0x10f | BuddyEmote | CNetworkService::FUN_14153e280 | partial | [Recv Buddy](Packet-Recv-Buddy) |
| server->client<br>receive | 0x10e | 0x110 | BuddyBadge | CNetworkService::FUN_14153f6c0 | partial | [Recv Buddy](Packet-Recv-Buddy) |
| server->client<br>receive | 0x47 | 0x48 | Buff | CSceneStateGame::OnBuff | partial | [Recv Buff](Packet-Recv-Buff) |
| server->client<br>receive | 0xe6 | 0xe8 | BypassKey | CNetworkService::OnBypassKey | partial | [Recv Bypass](Packet-Recv-Bypass) |
| server->client<br>receive | 0xf2 | 0xf4 | CameraInterpolation | CSceneStateGame::FUN_14173a5b0 | partial | [Recv Camera](Packet-Recv-Camera) |
| server->client<br>receive | 0xda | 0xdc | CardReverseGame | UICardReverseGameDialog::OnLoadInit | partial | [Recv Card](Packet-Recv-Card) |
| server->client<br>receive | 0xad | 0xaf | Cash | CCashMarketMan::SendCashMode0 | partial | [Recv Cash](Packet-Recv-Cash) |
| server->client<br>receive | 0xc8 | 0xca | ChangeAttributes | PetRemakeOptionBoard::vfunc_7 | partial | [Recv Change](Packet-Recv-Change) |
| server->client<br>receive | 0xc9 | 0xcb | ChangeAttributesScroll | UIItemRemakeScrollDialog::FUN_140f59ad0 | partial | [Recv Change](Packet-Recv-Change) |
| server->client<br>receive | 0xfe | 0x100 | ChangeBackground | CSceneStateGame::OnChangeBackground | full | [Recv Change](Packet-Recv-Change) |
| server->client<br>receive | 0xb8 | 0xba | CharMaxCount | CNetworkService::OnCharMaxCount | full | [Recv Char](Packet-Recv-Char) |
| server->client<br>receive | 0xc | 0xc | CharacterList | CSceneStateGame::OnCharacterList | partial | [Recv<br>Character](Packet-Recv-Character) |
| server->client<br>receive | 0x46 | 0x47 | CharacterCreate | — | none | [Recv<br>Character](Packet-Recv-Character) |
| server->client<br>receive | 0x78 | 0x7a | CharacterInfo | UIPopUpMenu::SendCharacterInfo | partial | [Recv<br>Character](Packet-Recv-Character) |
| server->client<br>receive | 0xdf | 0xe1 | CharacterAbility | CCharacterAbilityManager::OnCharacterAbility | partial | [Recv<br>Character](Packet-Recv-Character) |
| server->client<br>receive | 0x126 | 0x128 | ChatStamp | CSceneStateGame::OnChatStamp | partial | [Recv Chat](Packet-Recv-Chat) |
| server->client<br>receive | 0xd3 | 0xd5 | CheckCharNameResult | CSceneStateGame::FUN_141737db0 | partial | [Recv Check](Packet-Recv-Check) |
| server->client<br>receive | 0x66 | 0x68 | Cinematic | CSceneStateGame::OnCinematic | partial | [Recv<br>Cinematic](Packet-Recv-Cinematic) |
| server->client<br>receive | 0xf6 | 0xf8 | Club | CClubClientManager::OnClub | partial | [Recv Club](Packet-Recv-Club) |
| server->client<br>receive | 0x3b | 0x3c | CurrencyToken | CSceneStateGame::OnCurrencyToken | partial | [Recv<br>Currency](Packet-Recv-Currency) |
| server->client<br>receive | 0xc5 | 0xc7 | DarkStream | CSceneStateGame::OnDarkStream | partial | [Recv Dark](Packet-Recv-Dark) |
| server->client<br>receive | 0x3 | 0x3 | DataPatch | CNetworkService::FUN_14153af40 | partial | [Recv Data](Packet-Recv-Data) |
| server->client<br>receive | 0xa6 | 0xa8 | DeadUser | CSceneStateGame::OnDeadUser | partial | [Recv Dead](Packet-Recv-Dead) |
| server->client<br>receive | 0x87 | 0x89 | DebugMode | — | none | [Recv Debug](Packet-Recv-Debug) |
| server->client<br>receive | 0xd9 | 0xdb | DebugState | — | none | [Recv Debug](Packet-Recv-Debug) |
| server->client<br>receive | 0x86 | 0x88 | DpsStat | CSceneStateGame::FUN_141731730 | partial | [Recv Dps](Packet-Recv-Dps) |
| server->client<br>receive | 0x1b | 0x1b | DungeonReward | UIDungeonRewardDialog::SendDungeonReward | partial | [Recv<br>Dungeon](Packet-Recv-Dungeon) |
| server->client<br>receive | 0xef | 0xf1 | DungeonMatch | CSceneStateGame::OnDungeonMatch | partial | [Recv<br>Dungeon](Packet-Recv-Dungeon) |
| server->client<br>receive | 0xf0 | 0xf2 | DungeonWaiting | — | none | [Recv<br>Dungeon](Packet-Recv-Dungeon) |
| server->client<br>receive | 0xfb | 0xfd | DungeonReviveCount | CSceneStateGame::OnDungeonReviveCount | full | [Recv<br>Dungeon](Packet-Recv-Dungeon) |
| server->client<br>receive | 0x100 | 0x102 | DungeonMission | — | none | [Recv<br>Dungeon](Packet-Recv-Dungeon) |
| server->client<br>receive | 0x109 | 0x10b | DungeonHelp | — | none | [Recv<br>Dungeon](Packet-Recv-Dungeon) |
| server->client<br>receive | 0xa7 | 0xa9 | DynamicChannel | CNetworkService::FUN_14153c4b0 | partial | [Recv<br>Dynamic](Packet-Recv-Dynamic) |
| server->client<br>receive | 0x124 | 0x126 | DynamicBanword | CNetworkService::OnDynamicBanWords | partial | [Recv<br>Dynamic](Packet-Recv-Dynamic) |
| server->client<br>receive | 0x1f | 0x1f | Emote | CSceneStateGame::FUN_141712a90 | partial | [Recv Emote](Packet-Recv-Emote) |
| server->client<br>receive | 0xbf | 0xc1 | EnchantScroll | CSceneStateGame::OnEnchantScroll | partial | [Recv<br>Enchant](Packet-Recv-Enchant) |
| server->client<br>receive | 0xaa | 0xac | EnterUgcMap | CSceneStateGame::FUN_1417373d0 | partial | [Recv Enter](Packet-Recv-Enter) |
| server->client<br>receive | 0xf7 | 0xf9 | EventReward | CSceneStateGame::OnEventReward | partial | [Recv Event](Packet-Recv-Event) |
| server->client<br>receive | 0x37 | 0x38 | ExpUp | CSceneStateGame::FUN_14171ab00 | partial | [Recv Exp](Packet-Recv-Exp) |
| server->client<br>receive | 0x17 | 0x17 | FieldAddUser | CSceneStateGame::OnAddUser | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x18 | 0x18 | FieldRemoveUser | CSceneStateGame::OnFieldRemoveUser | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x19 | 0x19 | FieldEntrance | CSceneStateGame::OnFieldEntrance | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x2b | 0x2b | FieldAddItem | CSceneStateGame::OnFieldAddItem | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x2c | 0x2c | FieldRemoveItem | CSceneStateGame::OnFieldRemoveItem | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x2d | 0x2d | FieldPickupItem | CSceneStateGame::OnFieldPickupItem | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x48 | 0x49 | FieldPortal | CSceneStateGame::OnFieldPortal | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x55 | 0x56 | FieldAddNpc | CSceneStateGame::OnFieldAddNpc | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x56 | 0x57 | FieldRemoveNpc | CSceneStateGame::FUN_1417195f0 | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x57 | 0x58 | FieldDeadNpc | CSceneStateGame::OnFieldDeadNpc | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x5a | 0x5b | FieldAddPet | CSceneStateGame::OnFieldAddPet | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x5b | 0x5c | FieldRemovePet | CSceneStateGame::FUN_14171a2e0 | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x9d | 0x9f | FieldMaid | CSceneStateGame::FUN_141732ac0 | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0xca | 0xcc | FieldProperty | CSceneStateGame::FUN_1417353e0 | partial | [Recv Field](Packet-Recv-Field) |
| server->client<br>receive | 0x8 | 0x8 | FinalizeReconnect | CNetworkService::OnRetransmitRequest | full | [Recv<br>Finalize](Packet-Recv-Finalize) |
| server->client<br>receive | 0x81 | 0x83 | FindFields | CSceneStateGame::OnFindFields | partial | [Recv Find](Packet-Recv-Find) |
| server->client<br>receive | 0xc4 | 0xc6 | Fishing | CSceneStateGame::FUN_141734c70 | partial | [Recv<br>Fishing](Packet-Recv-Fishing) |
| server->client<br>receive | 0x7b | 0x7d | FittingDoll | CSceneStateGame::FUN_14172b350 | partial | [Recv<br>Fitting](Packet-Recv-Fitting) |
| server->client<br>receive | 0x70 | 0x72 | FollowNpc | CSceneStateGame::OnFollowNpc | partial | [Recv Follow](Packet-Recv-Follow) |
| server->client<br>receive | 0x4d | 0x4e | FunctionCube | CSceneStateGame::FUN_1417212a0 | partial | [Recv<br>Function](Packet-Recv-Function) |
| server->client<br>receive | 0x23 | 0x23 | FurnishingStorage | CSceneStateGame::FUN_141715bd0 | partial | [Recv<br>Furnishing](Packet-Recv-Furnishing) |
| server->client<br>receive | 0x24 | 0x24 | FurnishingInventory | CSceneStateGame::OnFurnishingInventory | partial | [Recv<br>Furnishing](Packet-Recv-Furnishing) |
| server->client<br>receive | 0x9c | 0x9e | Gamble | UITalkManager::FUN_141b1eb90 | partial | [Recv Gamble](Packet-Recv-Gamble) |
| server->client<br>receive | 0xf | 0xf | GameToLogin | CNetworkService::FUN_14153bc00 | partial | [Recv Game](Packet-Recv-Game) |
| server->client<br>receive | 0x10 | 0x10 | GameToGame | CNetworkService::FUN_14153be30 | partial | [Recv Game](Packet-Recv-Game) |
| server->client<br>receive | 0xb2 | 0xb4 | GameEvent | GameEventManagerCli::Dispatch | full | [Recv Game](Packet-Recv-Game) |
| server->client<br>receive | 0xcb | 0xcd | GameEventUserValue | CSceneStateGame::FUN_141735410 | partial | [Recv Game](Packet-Recv-Game) |
| server->client<br>receive | 0x107 | 0x109 | GlamourAnvil | — | none | [Recv<br>Glamour](Packet-Recv-Glamour) |
| server->client<br>receive | 0xc1 | 0xc3 | GlobalPortal | CSceneStateGame::OnGlobalPortal | partial | [Recv Global](Packet-Recv-Global) |
| server->client<br>receive | 0xd6 | 0xd8 | GlobalFactor | CSceneStateGame::OnGlobalFactor | partial | [Recv Global](Packet-Recv-Global) |
| server->client<br>receive | 0x106 | 0x108 | GmCommand | CSceneStateGame::OnGmCommand | partial | [Recv Gm](Packet-Recv-Gm) |
| server->client<br>receive | 0x8b | 0x8d | GroupChat | CGroupChatManager::Create | partial | [Recv Group](Packet-Recv-Group) |
| server->client<br>receive | 0x6e | 0x70 | GuideObject | CSceneStateGame::FUN_14172c170 | partial | [Recv Guide](Packet-Recv-Guide) |
| server->client<br>receive | 0x89 | 0x8b | GuideRecord | CSceneStateGame::FUN_141731160 | partial | [Recv Guide](Packet-Recv-Guide) |
| server->client<br>receive | 0x8a | 0x8c | Guild | CGuildManager::FUN_1413b6370 | partial | [Recv Guild](Packet-Recv-Guild) |
| server->client<br>receive | 0x6d | 0x6f | Gvg | CNetworkService::OnGvg | partial | [Recv Gvg](Packet-Recv-Gvg) |
| server->client<br>receive | 0x76 | 0x78 | HideVibrate | CSceneStateGame::OnHideVibrate | partial | [Recv Hide](Packet-Recv-Hide) |
| server->client<br>receive | 0x12b | 0x12d | HideAndSeek | CSceneStateGame::OnHideAndSeek | partial | [Recv Hide](Packet-Recv-Hide) |
| server->client<br>receive | 0xb7 | 0xb9 | HomeCommand | CSceneStateGame::FUN_1417340f0 | partial | [Recv Home](Packet-Recv-Home) |
| server->client<br>receive | 0xdc | 0xde | HomeBank | CSceneStateGame::OnHomeBank | partial | [Recv Home](Packet-Recv-Home) |
| server->client<br>receive | 0xdd | 0xdf | HomeDoctor | CSceneStateGame::OnHomeDoctor | partial | [Recv Home](Packet-Recv-Home) |
| server->client<br>receive | 0xea | 0xec | HomeAction | CSceneStateGame::FUN_141738b40 | partial | [Recv Home](Packet-Recv-Home) |
| server->client<br>receive | 0xf8 | 0xfa | HomeInvite | CSceneStateGame::OnHomeInvite | partial | [Recv Home](Packet-Recv-Home) |
| server->client<br>receive | 0x138 | 0x13a | HomeBlock | CSceneStateGame::OnHomeBlock | partial | [Recv Home](Packet-Recv-Home) |
| server->client<br>receive | 0xee | 0xf0 | InGameRank | — | none | [Recv In](Packet-Recv-In) |
| server->client<br>receive | 0xb1 | 0xb3 | Insignia | CSceneStateGame::OnNametag | partial | [Recv<br>Insignia](Packet-Recv-Insignia) |
| server->client<br>receive | 0x59 | 0x5a | InteractNpc | CSceneStateGame::OnInteractNpc | partial | [Recv<br>Interact](Packet-Recv-Interact) |
| server->client<br>receive | 0x63 | 0x65 | InteractObject | CSceneStateGame::OnInteractObject | partial | [Recv<br>Interact](Packet-Recv-Interact) |
| server->client<br>receive | 0x83 | 0x85 | InvincibleEffect | CSceneStateGame::OnInvincibleEffect | partial | [Recv<br>Invincible](Packet-Recv-Invincible) |
| server->client<br>receive | 0x20 | 0x20 | ItemPutOnOrOff | CSceneStateGame::OnItemPutOnOrOff | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x21 | 0x21 | ItemInventory | CSceneStateGame::OnItemInventory | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x25 | 0x25 | ItemPutOn | CSceneStateGame::OnItemPutOn | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x26 | 0x26 | ItemPutOff | CSceneStateGame::OnItemPutOff | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x27 | 0x27 | ItemSkinPutOn | CSceneStateGame::FUN_141716d10 | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x28 | 0x28 | ItemSkinPutOff | CSceneStateGame::OnItemSkinPutOff | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x29 | 0x29 | ItemDrop | CSceneStateGame::FUN_141717560 | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x2a | 0x2a | ItemUpdate | CSceneStateGame::OnItemUpdate | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x74 | 0x76 | ItemMerge | CSceneStateGame::OnItemFusion | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x96 | 0x98 | ItemDismantle | CSceneStateGame::FUN_141731ac0 | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x97 | 0x99 | ItemEnchant | CSceneStateGame::OnItemEnchant | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0xab | 0xad | ItemUse | CSceneStateGame::FUN_141739910 | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0xac | 0xae | ItemBox | CSceneStateGame::OnItemBox | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0xba | 0xbc | ItemDropNotice | CSceneStateGame::OnItemDropNotice | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0xdb | 0xdd | ItemLock | CSceneStateGame::FUN_141731af0 | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0xde | 0xe0 | ItemSocketSystem | CSceneStateGame::OnItemSocketSystem | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0xe3 | 0xe5 | ItemSocketScroll | UIItemSocketScrollDialog::SendItemSocketScroll | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0xe4 | 0xe6 | ItemRepackage | — | none | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0xf5 | 0xf7 | ItemScript | CSceneStateGame::OnItemScript | partial | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x102 | 0x104 | ItemExchange | — | none | [Recv Item](Packet-Recv-Item) |
| server->client<br>receive | 0x49 | 0x4a | Job | CSceneStateGame::OnJob | partial | [Recv Job](Packet-Recv-Job) |
| server->client<br>receive | 0x6f | 0x71 | KeyTable | CKeyTable::OnKeyTable | partial | [Recv Key](Packet-Recv-Key) |
| server->client<br>receive | 0x11b | 0x11d | Lapenshard | CSceneStateGame::OnLapenshard | partial | [Recv<br>Lapenshard](Packet-Recv-Lapenshard) |
| server->client<br>receive | 0xf4 | 0xf6 | LegionBattle | CSceneStateGame::FUN_14173a720 | partial | [Recv Legion](Packet-Recv-Legion) |
| server->client<br>receive | 0x38 | 0x39 | LevelUp | CSceneStateGame::OnLevelUp | partial | [Recv Level](Packet-Recv-Level) |
| server->client<br>receive | 0x73 | 0x75 | Liftable | CSceneStateGame::OnLiftable | partial | [Recv<br>Liftable](Packet-Recv-Liftable) |
| server->client<br>receive | 0x12e | 0x130 | LimitBreak | CSceneStateGame::OnLimitBreak | partial | [Recv Limit](Packet-Recv-Limit) |
| server->client<br>receive | 0x6a | 0x6c | LoadCubes | CSceneStateGame::OnLoadCubes | partial | [Recv Load](Packet-Recv-Load) |
| server->client<br>receive | 0x7d | 0x7f | LoadUgcMap | CSceneStateGame::OnLoadUgcMap | partial | [Recv Load](Packet-Recv-Load) |
| server->client<br>receive | 0xe9 | 0xeb | LocalCamera | CSceneStateGame::OnLocalCamera | partial | [Recv Local](Packet-Recv-Local) |
| server->client<br>receive | 0xa | 0xa | LoginResult | CNetworkService::OnLoginResult | partial | [Recv Login](Packet-Recv-Login) |
| server->client<br>receive | 0xe | 0xe | LoginToGame | CNetworkService::FUN_14153b570 | partial | [Recv Login](Packet-Recv-Login) |
| server->client<br>receive | 0xa9 | 0xab | MaidCraftItem | CManufactureManager::SendRequest4 | partial | [Recv Maid](Packet-Recv-Maid) |
| server->client<br>receive | 0x54 | 0x55 | Mail | CSceneStateGame::FUN_141721cd0 | partial | [Recv Mail](Packet-Recv-Mail) |
| server->client<br>receive | 0xe5 | 0xe7 | Mapleopoly | UIBlueMarbleGameDialog::vfunc_79 | partial | [Recv<br>Mapleopoly](Packet-Recv-Mapleopoly) |
| server->client<br>receive | 0x60 | 0x62 | MassiveEvent | CSceneStateGame::OnMassiveEvent | partial | [Recv<br>Massive](Packet-Recv-Massive) |
| server->client<br>receive | 0xcd | 0xcf | Mastery | CSceneStateGame::OnMastery | partial | [Recv<br>Mastery](Packet-Recv-Mastery) |
| server->client<br>receive | 0x10a | 0x10c | Mentor | CInstrumentManager::OnPacket | partial | [Recv Mentor](Packet-Recv-Mentor) |
| server->client<br>receive | 0x3a | 0x3b | Meret | CSceneStateGame::OnMeret | partial | [Recv Meret](Packet-Recv-Meret) |
| server->client<br>receive | 0x6c | 0x6e | MeretMarket | CMeratMarketMan::OnMeretMarket | partial | [Recv Meret](Packet-Recv-Meret) |
| server->client<br>receive | 0x117 | 0x119 | MeretUse | CSceneStateGame::FUN_14171bad0 | partial | [Recv Meret](Packet-Recv-Meret) |
| server->client<br>receive | 0x39 | 0x3a | Meso | CSceneStateGame::OnMeso | partial | [Recv Meso](Packet-Recv-Meso) |
| server->client<br>receive | 0x99 | 0x9b | MesoMarket | CMesoMarketMan::OnMesoMarket | full | [Recv Meso](Packet-Recv-Meso) |
| server->client<br>receive | 0x1e | 0x1e | MessengerBrowser | — | none | [Recv<br>Messenger](Packet-Recv-Messenger) |
| server->client<br>receive | 0x12c | 0x12e | MessengerBrowserStamp | CSceneStateGame::OnMessengerBrowserStamp | partial | [Recv<br>Messenger](Packet-Recv-Messenger) |
| server->client<br>receive | 0x114 | 0x116 | Microgame | FUN_140b73d60 | partial | [Recv<br>Microgame](Packet-Recv-Microgame) |
| server->client<br>receive | 0x121 | 0x123 | MinimapPing | CSceneStateGame::OnMinimapPing | partial | [Recv<br>Minimap](Packet-Recv-Minimap) |
| server->client<br>receive | 0xd | 0xd | MoveResult | CNetworkService::FUN_14153b440 | partial | [Recv Move](Packet-Recv-Move) |
| server->client<br>receive | 0x85 | 0x87 | MoveEventField | — | none | [Recv Move](Packet-Recv-Move) |
| server->client<br>receive | 0x122 | 0x124 | MsgBox | — | none | [Recv Msg](Packet-Recv-Msg) |
| server->client<br>receive | 0xae | 0xb0 | MyInfo | CSceneStateGame::OnMyInfo | partial | [Recv My](Packet-Recv-My) |
| server->client<br>receive | 0x9f | 0xa1 | NewsNotification | CSceneStateGame::FUN_141733440 | partial | [Recv News](Packet-Recv-News) |
| server->client<br>receive | 0x71 | 0x73 | Notice | CSceneStateGame::FUN_141728c20 | partial | [Recv Notice](Packet-Recv-Notice) |
| server->client<br>receive | 0xcf | 0xd1 | NoticeDialog | UILoginNotice::SendNoticeDialog | partial | [Recv Notice](Packet-Recv-Notice) |
| server->client<br>receive | 0x4a | 0x4b | NpcMonologue | — | none | [Recv Npc](Packet-Recv-Npc) |
| server->client<br>receive | 0x4b | 0x4c | NpcTalk | CSceneStateGame::FUN_141719a30 | partial | [Recv Npc](Packet-Recv-Npc) |
| server->client<br>receive | 0x58 | 0x59 | NpcControl | CSceneStateGame::OnNpcControl | partial | [Recv Npc](Packet-Recv-Npc) |
| server->client<br>receive | 0xe7 | 0xe9 | NpcRide | CSceneStateGame::OnNpcRide | partial | [Recv Npc](Packet-Recv-Npc) |
| server->client<br>receive | 0xe8 | 0xea | NpcNotice | CSceneStateGame::FUN_141738430 | partial | [Recv Npc](Packet-Recv-Npc) |
| server->client<br>receive | 0xc6 | 0xc8 | NpsInfo | CNetworkService::FUN_14153e0d0 | partial | [Recv Nps](Packet-Recv-Nps) |
| server->client<br>receive | 0x0 | 0x0 | Null | — | none | [Recv Null](Packet-Recv-Null) |
| server->client<br>receive | 0xf1 | 0xf3 | OneTimeEffect | CSceneStateGame::OnOneTimeEffect | partial | [Recv One](Packet-Recv-One) |
| server->client<br>receive | 0x53 | 0x54 | Party | CPartyManager::OnParty | partial | [Recv Party](Packet-Recv-Party) |
| server->client<br>receive | 0xbb | 0xbd | PartySearch | CPartyManager::OnMatchParty | full | [Recv Party](Packet-Recv-Party) |
| server->client<br>receive | 0x12d | 0x12f | Payback | PaybackManagerClient::OnPaybackPacket | partial | [Recv<br>Payback](Packet-Recv-Payback) |
| server->client<br>receive | 0xa5 | 0xa7 | PcBangBonus | UIPcBangDialog::vfunc_28 | partial | [Recv Pc](Packet-Recv-Pc) |
| server->client<br>receive | 0xce | 0xd0 | PetInventory | CSceneStateGame::FUN_1417132b0 | partial | [Recv Pet](Packet-Recv-Pet) |
| server->client<br>receive | 0x108 | 0x10a | PetSkinBadge | — | none | [Recv Pet](Packet-Recv-Pet) |
| server->client<br>receive | 0x6 | 0x6 | Ping | CNetworkService::OnPingRequest | partial | [Recv Ping](Packet-Recv-Ping) |
| server->client<br>receive | 0xd4 | 0xd6 | PlatformProtectPacket | — | none | [Recv<br>Platform](Packet-Recv-Platform) |
| server->client<br>receive | 0x95 | 0x97 | PlayNpcSound | CSceneStateGame::OnPlayNpcSound | partial | [Recv Play](Packet-Recv-Play) |
| server->client<br>receive | 0xc3 | 0xc5 | PlaySystemSound | CSceneStateGame::OnPlaySystemSound | partial | [Recv Play](Packet-Recv-Play) |
| server->client<br>receive | 0xc7 | 0xc9 | PlayInstrument | CSceneStateGame::FUN_1417353b0 | partial | [Recv Play](Packet-Recv-Play) |
| server->client<br>receive | 0xd8 | 0xda | PlayArcade | CSceneStateGame::OnPlayArcade | partial | [Recv Play](Packet-Recv-Play) |
| server->client<br>receive | 0xa3 | 0xa5 | PlayerKillNotice | CSceneStateGame::OnPlayerKillNotice | partial | [Recv Player](Packet-Recv-Player) |
| server->client<br>receive | 0x105 | 0x107 | PlayerHost | CSceneStateGame::FUN_14173b5a0 | partial | [Recv Player](Packet-Recv-Player) |
| server->client<br>receive | 0xbe | 0xc0 | PotentialAbility | CSceneStateGame::FUN_141734930 | partial | [Recv<br>Potential](Packet-Recv-Potential) |
| server->client<br>receive | 0xeb | 0xed | PremiumClub | CSceneStateGame::OnPremiumClub | partial | [Recv<br>Premium](Packet-Recv-Premium) |
| server->client<br>receive | 0x11c | 0x11e | Prestige | CSceneStateGame::OnPrestige | partial | [Recv<br>Prestige](Packet-Recv-Prestige) |
| server->client<br>receive | 0x7e | 0x80 | ProxyGameObj | CSceneStateGame::FUN_14172f500 | partial | [Recv Proxy](Packet-Recv-Proxy) |
| server->client<br>receive | 0xb6 | 0xb8 | Pvp | CSceneStateGame::OnPvp | partial | [Recv Pvp](Packet-Recv-Pvp) |
| server->client<br>receive | 0x52 | 0x53 | Quest | CQuestManager::OnQuest | partial | [Recv Quest](Packet-Recv-Quest) |
| server->client<br>receive | 0xc2 | 0xc4 | QuizEvent | CSceneStateGame::OnQuizEvent | partial | [Recv Quiz](Packet-Recv-Quiz) |
| server->client<br>receive | 0x8d | 0x8f | Rank | CInstrumentManager::OnPacket | partial | [Recv Rank](Packet-Recv-Rank) |
| server->client<br>receive | 0x115 | 0x117 | Reactor | CSceneStateGame::OnReactor | partial | [Recv<br>Reactor](Packet-Recv-Reactor) |
| server->client<br>receive | 0x8c | 0x8e | RecallUser | CSceneStateGame::FUN_141731c10 | partial | [Recv Recall](Packet-Recv-Recall) |
| server->client<br>receive | 0xbc | 0xbe | RecallScroll | CSceneStateGame::OnRecallScroll | partial | [Recv Recall](Packet-Recv-Recall) |
| server->client<br>receive | 0x5 | 0x5 | Reconnect | CNetworkService::FUN_14153b1c0 | partial | [Recv<br>Reconnect](Packet-Recv-Reconnect) |
| server->client<br>receive | 0x7 | 0x7 | ReconnectUnk | CNetworkService::FUN_14153b2d0 | full | [Recv<br>Reconnect](Packet-Recv-Reconnect) |
| server->client<br>receive | 0x4c | 0x4d | RegionSkill | CSceneStateGame::OnRegionSkill | partial | [Recv Region](Packet-Recv-Region) |
| server->client<br>receive | 0x72 | 0x74 | RelocateWorld | CNetworkService::FUN_14153c0c0 | partial | [Recv<br>Relocate](Packet-Recv-Relocate) |
| server->client<br>receive | 0x1 | 0x1 | RequestVersion | CNetworkService::FUN_14153ad10 | partial | [Recv<br>Request](Packet-Recv-Request) |
| server->client<br>receive | 0x4 | 0x4 | RequestKey | CNetworkService::FUN_14153b010 | partial | [Recv<br>Request](Packet-Recv-Request) |
| server->client<br>receive | 0x9 | 0x9 | RequestLogin | CSceneStateGame::OnRequestLogin | partial | [Recv<br>Request](Packet-Recv-Request) |
| server->client<br>receive | 0x12 | 0x12 | RequestHeartbeat | CNetworkService::OnHeartbeatRequest | partial | [Recv<br>Request](Packet-Recv-Request) |
| server->client<br>receive | 0x13 | 0x13 | RequestClientTickSync | CNetworkService::FUN_14153a780 | partial | [Recv<br>Request](Packet-Recv-Request) |
| server->client<br>receive | 0x16 | 0x16 | RequestFieldEnter | CSceneStateGame::FUN_14170f930 | partial | [Recv<br>Request](Packet-Recv-Request) |
| server->client<br>receive | 0x125 | 0x127 | RequestSystemInfo | CNetworkService::OnSystemInfoRequest | partial | [Recv<br>Request](Packet-Recv-Request) |
| server->client<br>receive | 0x11 | 0x11 | ResponseTimeSync | CNetworkService::OnTimeSyncResponse | partial | [Recv<br>Response](Packet-Recv-Response) |
| server->client<br>receive | 0x69 | 0x6b | ResponseCube | CSceneStateGame::OnResponseCube | partial | [Recv<br>Response](Packet-Recv-Response) |
| server->client<br>receive | 0x79 | 0x7b | ResponseRide | CSceneStateGame::OnResponseRide | partial | [Recv<br>Response](Packet-Recv-Response) |
| server->client<br>receive | 0xcc | 0xce | ResponsePet | CPetManager::OnResponsePet | partial | [Recv<br>Response](Packet-Recv-Response) |
| server->client<br>receive | 0x33 | 0x34 | RevivalConfirm | CSceneStateGame::OnRevivalConfirm | partial | [Recv<br>Revival](Packet-Recv-Revival) |
| server->client<br>receive | 0x34 | 0x35 | Revival | CSceneStateGame::OnRevival | partial | [Recv<br>Revival](Packet-Recv-Revival) |
| server->client<br>receive | 0x35 | 0x36 | RevivalCount | CSceneStateGame::OnRevivalCount | partial | [Recv<br>Revival](Packet-Recv-Revival) |
| server->client<br>receive | 0x7a | 0x7c | RideSync | CSceneStateGame::OnRideSync | partial | [Recv Ride](Packet-Recv-Ride) |
| server->client<br>receive | 0x1a | 0x1a | RoomDungeon | CSceneStateGame::OnRoomDungeon | partial | [Recv Room](Packet-Recv-Room) |
| server->client<br>receive | 0x50 | 0x51 | RoomTimer | — | none | [Recv Room](Packet-Recv-Room) |
| server->client<br>receive | 0xff | 0x101 | RoomStageDungeon | CNetworkService::FUN_14153e180 | partial | [Recv Room](Packet-Recv-Room) |
| server->client<br>receive | 0xb | 0xb | ServerList | — | none | [Recv Server](Packet-Recv-Server) |
| server->client<br>receive | 0x15 | 0x15 | ServerEnter | CSceneStateGame::OnServerEnter | partial | [Recv Server](Packet-Recv-Server) |
| server->client<br>receive | 0x68 | 0x6a | SetCraftMode | CSceneStateGame::OnSetCraftMode | partial | [Recv Set](Packet-Recv-Set) |
| server->client<br>receive | 0xb5 | 0xb7 | SetPcBang | CSceneStateGame::OnSetPcbang | partial | [Recv Set](Packet-Recv-Set) |
| server->client<br>receive | 0xe0 | 0xe2 | ShadowBuff | — | none | [Recv Shadow](Packet-Recv-Shadow) |
| server->client<br>receive | 0xe1 | 0xe3 | ShadowExpedition | — | none | [Recv Shadow](Packet-Recv-Shadow) |
| server->client<br>receive | 0x51 | 0x52 | Shop | FUN_141425fc0 | partial | [Recv Shop](Packet-Recv-Shop) |
| server->client<br>receive | 0x77 | 0x79 | ShowVibrate | CSceneStateGame::OnShowVibrate | partial | [Recv Show](Packet-Recv-Show) |
| server->client<br>receive | 0x3c | 0x3d | SkillUse | CSceneStateGame::OnSkillUse | partial | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0x3d | 0x3e | SkillDamage | CSceneStateGame::OnSkillDamage | partial | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0x3e | 0x3f | SkillSync | CSceneStateGame::FUN_141718150 | partial | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0x3f | 0x40 | SkillCancel | CSceneStateGame::OnSkillCancel | partial | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0x40 | 0x41 | SkillUseFailed | CSceneStateGame::OnSkillUseFailed | partial | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0x42 | 0x43 | SkillCooldown | CSceneStateGame::OnSkillCooldown | partial | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0x43 | 0x44 | SkillResetCooldown | CSceneStateGame::OnSkillResetCooldown | partial | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0x44 | 0x45 | SkillPoint | CSceneStateGame::FUN_14172f210 | partial | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0xd1 | 0xd3 | SkillMacro | CSceneStateGame::OnSkillMacro | partial | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0x10c | 0x10e | SkillBookTree | — | none | [Recv Skill](Packet-Recv-Skill) |
| server->client<br>receive | 0xa0 | 0xa2 | SmartRecommendBilling | UISmartRecommendBillingDialog::vfunc_28 | partial | [Recv Smart](Packet-Recv-Smart) |
| server->client<br>receive | 0xd7 | 0xd9 | SmartPush | CSceneStateGame::OnSmartPush | partial | [Recv Smart](Packet-Recv-Smart) |
| server->client<br>receive | 0x11a | 0x11c | SpectateMushtopia | CSceneStateGame::OnSpectateMushtopia | partial | [Recv<br>Spectate](Packet-Recv-Spectate) |
| server->client<br>receive | 0x2e | 0x2f | Stat | CSceneStateGame::OnStat | partial | [Recv Stat](Packet-Recv-Stat) |
| server->client<br>receive | 0x41 | 0x42 | StateSkill | CSceneStateGame::OnStateSkill | partial | [Recv State](Packet-Recv-State) |
| server->client<br>receive | 0x64 | 0x66 | StateConsumeEp | CSceneStateGame::OnStateConsumeEp | partial | [Recv State](Packet-Recv-State) |
| server->client<br>receive | 0x65 | 0x67 | StateFallDamage | CSceneStateGame::OnStateFallDamage | partial | [Recv State](Packet-Recv-State) |
| server->client<br>receive | 0xfa | 0xfc | StateFishingData | CSceneStateGame::OnStateFishingData | partial | [Recv State](Packet-Recv-State) |
| server->client<br>receive | 0xed | 0xef | SteamCashShop | CClientPlatformTencent::vfunc_42 | partial | [Recv Steam](Packet-Recv-Steam) |
| server->client<br>receive | 0x22 | 0x22 | StorageInventory | — | none | [Recv<br>Storage](Packet-Recv-Storage) |
| server->client<br>receive | 0x88 | 0x8a | StoryBook | — | none | [Recv Story](Packet-Recv-Story) |
| server->client<br>receive | 0x112 | 0x114 | SuperWorldChat | CNetworkService::FUN_14153f8c0 | partial | [Recv Super](Packet-Recv-Super) |
| server->client<br>receive | 0x116 | 0x118 | SurvivalEvent | — | none | [Recv<br>Survival](Packet-Recv-Survival) |
| server->client<br>receive | 0x119 | 0x11b | Survival | — | none | [Recv<br>Survival](Packet-Recv-Survival) |
| server->client<br>receive | 0x14 | 0x14 | SyncNumber | CNetworkService::FUN_14153a820 | partial | [Recv Sync](Packet-Recv-Sync) |
| server->client<br>receive | 0x5c | 0x5d | SyncPetTamingPoint | CSceneStateGame::OnSyncPetTamingPoint | partial | [Recv Sync](Packet-Recv-Sync) |
| server->client<br>receive | 0x10f | 0x111 | SyncWorld | WorldService::SendSyncWorld | partial | [Recv Sync](Packet-Recv-Sync) |
| server->client<br>receive | 0x120 | 0x122 | SyncValue | CSceneStateGame::FUN_14173ddf0 | partial | [Recv Sync](Packet-Recv-Sync) |
| server->client<br>receive | 0xa1 | 0xa3 | SystemShop | CSceneStateGame::OnSystemShop | partial | [Recv System](Packet-Recv-System) |
| server->client<br>receive | 0xf9 | 0xfb | TaskEvent | CSceneStateGame::FUN_141736240 | partial | [Recv Task](Packet-Recv-Task) |
| server->client<br>receive | 0x80 | 0x82 | Taxi | CSceneStateGame::FUN_141731470 | partial | [Recv Taxi](Packet-Recv-Taxi) |
| server->client<br>receive | 0x9a | 0x9c | TeamPvp | — | none | [Recv Team](Packet-Recv-Team) |
| server->client<br>receive | 0x137 | 0x139 | TermTag | CInstrumentManager::OnPacket | partial | [Recv Term](Packet-Recv-Term) |
| server->client<br>receive | 0xf3 | 0xf5 | TimeScale | CSceneStateGame::OnTimeScale | partial | [Recv Time](Packet-Recv-Time) |
| server->client<br>receive | 0x5d | 0x5e | Tombstone | CSceneStateGame::OnTombstone | partial | [Recv<br>Tombstone](Packet-Recv-Tombstone) |
| server->client<br>receive | 0x82 | 0x84 | Trade | CTradeManagerEx::OnTrade | partial | [Recv Trade](Packet-Recv-Trade) |
| server->client<br>receive | 0x104 | 0x106 | TransferEnchant | UIItemEnchantTransformDialog::OnSubmitTransform | partial | [Recv<br>Transfer](Packet-Recv-Transfer) |
| server->client<br>receive | 0x118 | 0x11a | TreeWatering | CSceneStateGame::FUN_14173ce30 | partial | [Recv Tree](Packet-Recv-Tree) |
| server->client<br>receive | 0x4e | 0x4f | Trigger | CSceneStateGame::FUN_141721270 | partial | [Recv<br>Trigger](Packet-Recv-Trigger) |
| server->client<br>receive | 0x6b | 0x6d | Ugc | CUgcManager::OnUgc | partial | [Recv Ugc](Packet-Recv-Ugc) |
| server->client<br>receive | 0x11d | 0x11f | Ugd | UIGameMakerMainDialog::vfunc_28 | partial | [Recv Ugd](Packet-Recv-Ugd) |
| server->client<br>receive | 0x94 | 0x96 | UiText | CSceneStateGame::FUN_141731190 | partial | [Recv Ui](Packet-Recv-Ui) |
| server->client<br>receive | 0xaf | 0xb1 | Unnamed 0xaf | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0xd2 | 0xd4 | Unnamed 0xd2 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0xd5 | 0xd7 | Unnamed 0xd5 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0xec | 0xee | Unnamed 0xec | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0xfd | 0xff | Unnamed 0xfd | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0x101 | 0x103 | Unnamed<br>0x101 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0x113 | 0x115 | Unnamed<br>0x113 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0x127 | 0x129 | Unnamed<br>0x127 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0x130 | 0x132 | Unnamed<br>0x130 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0x131 | 0x133 | Unnamed<br>0x131 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0x135 | 0x137 | Unnamed<br>0x135 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0x136 | 0x138 | Unnamed<br>0x136 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0x139 | 0x13b | Unnamed<br>0x139 | — | none | [Recv<br>Unnamed](Packet-Recv-Unnamed) |
| server->client<br>receive | 0x1c | 0x1c | UserSync | CSceneStateGame::OnUserSync | partial | [Recv User](Packet-Recv-User) |
| server->client<br>receive | 0x1d | 0x1d | UserChat | UIDebugPacketDialog::OnPacketCount | partial | [Recv User](Packet-Recv-User) |
| server->client<br>receive | 0x2f | 0x30 | UserBattle | CSceneStateGame::OnUserBattle | partial | [Recv User](Packet-Recv-User) |
| server->client<br>receive | 0x30 | 0x31 | UserSkinColor | CSceneStateGame::OnUserSkinColor | partial | [Recv User](Packet-Recv-User) |
| server->client<br>receive | 0x36 | 0x37 | UserState | CSceneStateGame::OnUserState | partial | [Recv User](Packet-Recv-User) |
| server->client<br>receive | 0x5f | 0x60 | UserMoveByPortal | CSceneStateGame::OnUserMoveByPortal | partial | [Recv User](Packet-Recv-User) |
| server->client<br>receive | 0x9e | 0xa0 | UserMaid | CSceneStateGame::FUN_141732af0 | partial | [Recv User](Packet-Recv-User) |
| server->client<br>receive | 0xa8 | 0xaa | UserEnv | CSceneStateGame::FUN_141736940 | partial | [Recv User](Packet-Recv-User) |
| server->client<br>receive | 0xbd | 0xbf | UserConditionEvent | — | none | [Recv User](Packet-Recv-User) |
| server->client<br>receive | 0x2 | 0x2 | VersionResult | CNetworkService::FUN_14153af70 | partial | [Recv<br>Version](Packet-Recv-Version) |
| server->client<br>receive | 0x75 | 0x77 | Vibrate | CSceneStateGame::FUN_14172a1c0 | partial | [Recv<br>Vibrate](Packet-Recv-Vibrate) |
| server->client<br>receive | 0xb4 | 0xb6 | WaitingTicketUpdate | — | none | [Recv<br>Waiting](Packet-Recv-Waiting) |
| server->client<br>receive | 0x123 | 0x125 | Wardrobe | UIClosetDialog::OnRenameConfirmed | partial | [Recv<br>Wardrobe](Packet-Recv-Wardrobe) |
| server->client<br>receive | 0x12f | 0x131 | WaterGunSkill | CSceneStateGame::FUN_14173f280 | partial | [Recv Water](Packet-Recv-Water) |
| server->client<br>receive | 0x9b | 0x9d | WebOpen | CSceneStateGame::OnWebOpen | partial | [Recv Web](Packet-Recv-Web) |
| server->client<br>receive | 0x128 | 0x12a | Wedding | CInstrumentManager::OnPacket | partial | [Recv<br>Wedding](Packet-Recv-Wedding) |
| server->client<br>receive | 0x12a | 0x12c | WeddingBillboard | UIWeddingBillboardDialog::OnLoadComplete | partial | [Recv<br>Wedding](Packet-Recv-Wedding) |
| server->client<br>receive | 0xb0 | 0xb2 | WorldShareInfo | CSceneStateGame::FUN_141733b30 | partial | [Recv World](Packet-Recv-World) |
| server->client<br>receive | 0xb9 | 0xbb | World | CSceneStateGame::FUN_1417343c0 | partial | [Recv World](Packet-Recv-World) |
| server->client<br>receive | 0x110 | 0x112 | WorldTimeSync | CNetworkService::FUN_14153a8a0 | partial | [Recv World](Packet-Recv-World) |
| server->client<br>receive | 0x11f | 0x121 | WorldChampion | CSceneStateGame::FUN_14173dfd0 | partial | [Recv World](Packet-Recv-World) |
| server->client<br>receive | 0x84 | 0x86 | Worldmap | — | none | [Recv<br>Worldmap](Packet-Recv-Worldmap) |
| client->server<br>send | 0x46 | 0x47 | Achieve | UIAchieveDialog::vfunc_28 | partial | [Send<br>Achieve](Packet-Send-Achieve) |
| client->server<br>send | 0x4f | 0x50 | Ah | — | none | [Send Ah](Packet-Send-Ah) |
| client->server<br>send | 0x66 | 0x67 | Attendance | UIAttendGiftDialog::OnAttendanceMsgBox | partial | [Send<br>Attendance](Packet-Send-Attendance) |
| client->server<br>send | 0x99 | 0x9a | AttributePoint | CStatPointManager::RequestAdd | partial | [Send<br>Attribute](Packet-Send-Attribute) |
| client->server<br>send | 0x47 | 0x48 | BadgeEquip | FUN_141271960 | partial | [Send Badge](Packet-Send-Badge) |
| client->server<br>send | 0x7c | 0x7d | Banword | — | none | [Send<br>Banword](Packet-Send-Banword) |
| client->server<br>send | 0x23 | 0x23 | Beauty | UIBeautyShopDialog::FUN_1418c9f20 | partial | [Send Beauty](Packet-Send-Beauty) |
| client->server<br>send | 0xa6 | 0xa7 | BirthdayCard | UIBirthdayCardDialog::SendBirthdayCard | partial | [Send<br>Birthday](Packet-Send-Birthday) |
| client->server<br>send | 0x5f | 0x60 | BlackMarket | CBlackMarketMan::SendBlackMarketMode2 | partial | [Send Black](Packet-Send-Black) |
| client->server<br>send | 0x43 | 0x44 | BonusGame | UITalkManager::FUN_141b1eb90 | partial | [Send Bonus](Packet-Send-Bonus) |
| client->server<br>send | 0x27 | 0x27 | Breakable | WorldService::FUN_141bc3560 | partial | [Send<br>Breakable](Packet-Send-Breakable) |
| client->server<br>send | 0x30 | 0x30 | Buddy | CBuddyManager::SendBuddyMode20 | partial | [Send Buddy](Packet-Send-Buddy) |
| client->server<br>send | 0xa3 | 0xa4 | BuddyEmote | CNetworkService::FUN_14153e280 | partial | [Send Buddy](Packet-Send-Buddy) |
| client->server<br>send | 0xa4 | 0xa5 | BuddyBadge | CoupleEffectSystem::FUN_140b0ead0 | partial | [Send Buddy](Packet-Send-Buddy) |
| client->server<br>send | 0x86 | 0x87 | CardReverseGame | UICardReverseGameDialog::vfunc_28 | partial | [Send Card](Packet-Send-Card) |
| client->server<br>send | 0x6a | 0x6b | Cash | CCashMarketMan::SendCashMode4 | partial | [Send Cash](Packet-Send-Cash) |
| client->server<br>send | 0x75 | 0x76 | ChangeAttributes | PetRemakeOptionBoard::vfunc_7 | partial | [Send Change](Packet-Send-Change) |
| client->server<br>send | 0x76 | 0x77 | ChangeAttributesScroll | UIItemRemakeScrollDialog::FUN_140f59ad0 | partial | [Send Change](Packet-Send-Change) |
| client->server<br>send | 0x3b | 0x3c | Channel | WorldService::FUN_141bc80c0 | partial | [Send<br>Channel](Packet-Send-Channel) |
| client->server<br>send | 0x9 | 0x9 | CharacterManagement | UICharacterCreateDialog::FUN_1418e3f50 | partial | [Send<br>Character](Packet-Send-Character) |
| client->server<br>send | 0x1e | 0x1e | CharacterInfo | UIPopUpMenu::SendCharacterInfo | partial | [Send<br>Character](Packet-Send-Character) |
| client->server<br>send | 0x89 | 0x8a | CharacterAbility | UICharacterAbilityDialog::vfunc_28 | partial | [Send<br>Character](Packet-Send-Character) |
| client->server<br>send | 0xb7 | 0xb9 | ChatSticker | CChatEmoticonCli::SendMessenger | partial | [Send Chat](Packet-Send-Chat) |
| client->server<br>send | 0x7d | 0x7e | CheckCharName | UIMessageBox::FUN_1419feae0 | partial | [Send Check](Packet-Send-Check) |
| client->server<br>send | 0x95 | 0x96 | Club | CClubCli::FUN_140b146e0 | partial | [Send Club](Packet-Send-Club) |
| client->server<br>send | 0x93 | 0x94 | ConstructShop | — | none | [Send<br>Construct](Packet-Send-Construct) |
| client->server<br>send | 0x56 | 0x57 | DpsMode | UIDPSDialog::vfunc_65 | partial | [Send Dps](Packet-Send-Dps) |
| client->server<br>send | 0x9d | 0x9e | DungeonReward | UIDungeonRewardDialog::SendDungeonReward | partial | [Send<br>Dungeon](Packet-Send-Dungeon) |
| client->server<br>send | 0xe | 0xe | DynamicBanword | CSceneStateGame::OnServerEnter | partial | [Send<br>Dynamic](Packet-Send-Dynamic) |
| client->server<br>send | 0x13 | 0x13 | Emote | UICoupleActionDialog::vfunc_28 | partial | [Send Emote](Packet-Send-Emote) |
| client->server<br>send | 0x71 | 0x72 | EnchantScroll | UIMasteryDialog::OnCastingFinished | partial | [Send<br>Enchant](Packet-Send-Enchant) |
| client->server<br>send | 0x85 | 0x86 | EnterEventField | UIEnterEventFieldDialog::OnEnterConfirm | partial | [Send Enter](Packet-Send-Enter) |
| client->server<br>send | 0x97 | 0x98 | EventReward | UITimeRunEventDialog::vfunc_28 | partial | [Send Event](Packet-Send-Event) |
| client->server<br>send | 0xb9 | 0xbb | FileHash | — | none | [Send File](Packet-Send-File) |
| client->server<br>send | 0x8 | 0x8 | FinalizeReconnect | COutPacketBuffer::RetransmitClientPackets | partial | [Send<br>Finalize](Packet-Send-Finalize) |
| client->server<br>send | 0x73 | 0x74 | Fishing | CFishingManager::OnCastingFinished | partial | [Send<br>Fishing](Packet-Send-Fishing) |
| client->server<br>send | 0x42 | 0x43 | FittingDoll | CNetworkService::SendFittingDoll | partial | [Send<br>Fitting](Packet-Send-Fitting) |
| client->server<br>send | 0x2e | 0x2e | FunctionCube | CFunctionCubeObject::vfunc_8 | partial | [Send<br>Function](Packet-Send-Function) |
| client->server<br>send | 0x53 | 0x54 | FurnishingStorage | CNetworkService::SendRetrieveFurnishingItem | partial | [Send<br>Furnishing](Packet-Send-Furnishing) |
| client->server<br>send | 0x60 | 0x61 | Gamble | UITalkManager::FUN_141b1eb90 | partial | [Send Gamble](Packet-Send-Gamble) |
| client->server<br>send | 0x72 | 0x73 | GlobalPortal | UIGlobalPortalDialog::SendGlobalPortal | partial | [Send Global](Packet-Send-Global) |
| client->server<br>send | 0x82 | 0x83 | GlobalFactor | CSceneStateGame::OnServerEnter | partial | [Send Global](Packet-Send-Global) |
| client->server<br>send | 0x4c | 0x4d | GroupChat | CGroupChatManager::Invite | partial | [Send Group](Packet-Send-Group) |
| client->server<br>send | 0x35 | 0x35 | GuideObjectSync | StatePcGuideObjectController::vfunc_0 | partial | [Send Guide](Packet-Send-Guide) |
| client->server<br>send | 0x57 | 0x58 | GuideRecord | CGuideManager::SendStates | partial | [Send Guide](Packet-Send-Guide) |
| client->server<br>send | 0x4b | 0x4c | Guild | CGuildManager::FUN_1413bbc10 | partial | [Send Guild](Packet-Send-Guild) |
| client->server<br>send | 0x90 | 0x91 | HomeAction | FUN_140dffeb0 | partial | [Send Home](Packet-Send-Home) |
| client->server<br>send | 0x6b | 0x6c | Insignia | UINameTagSymbolSettingDialog::vfunc_28 | partial | [Send<br>Insignia](Packet-Send-Insignia) |
| client->server<br>send | 0x31 | 0x31 | InteractObject | UIObjectCreateDialog::vfunc_28 | partial | [Send<br>Interact](Packet-Send-Interact) |
| client->server<br>send | 0x32 | 0x32 | InteractNpc | CNpc::SendInteractNpc | partial | [Send<br>Interact](Packet-Send-Interact) |
| client->server<br>send | 0x16 | 0x16 | ItemEquip | EquipSlot::vfunc_18 | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0x3f | 0x40 | ItemMerge | UIItemMergeOptionDialog::RequestPreview | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0x5a | 0x5b | ItemDismantle | CItemBreakManager::SendItemDismantleMode1 | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0x88 | 0x89 | ItemSocketSystem | SendItemSocketSystem | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0x8b | 0x8c | ItemSocketScroll | UIItemSocketScrollDialog::SendItemSocketScroll | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0x8c | 0x8d | ItemRepack | UIItemRePackingScrollDialog::vfunc_28 | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0x9a | 0x9b | ItemRepeat | UIItemCreateDialog::FUN_1419b54a0 | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0x9b | 0x9c | ItemExchangeScroll | ItemExchangeSlot::vfunc_18 | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0x9e | 0x9f | ItemBillboard | UIItemBillBoardDialog::SendItemBillboard | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0xa0 | 0xa1 | ItemExtractionScroll | UIItemExtractionScrollDialog::SendItemExtractionScroll | partial | [Send Item](Packet-Send-Item) |
| client->server<br>send | 0x25 | 0x25 | Job | UISkillBookTreeDialog::RequestJob | partial | [Send Job](Packet-Send-Job) |
| client->server<br>send | 0x3a | 0x3b | KeyTable | CKeyTable::SendKeyTableMode1 | partial | [Send Key](Packet-Send-Key) |
| client->server<br>send | 0xad | 0xaf | Lapenshard | UILapenshardUpgradeTab::vfunc_6 | partial | [Send<br>Lapenshard](Packet-Send-Lapenshard) |
| client->server<br>send | 0x3c | 0x3d | Liftable | LiftCubeAction::vfunc_2 | partial | [Send<br>Liftable](Packet-Send-Liftable) |
| client->server<br>send | 0xbc | 0xbe | LimitBreak | UIUnlimitedEnchantDialog::SendLimitBreakMode0 | partial | [Send Limit](Packet-Send-Limit) |
| client->server<br>send | 0x55 | 0x56 | LogSend | CBigDataLogSystem::SendStatistics | partial | [Send Log](Packet-Send-Log) |
| client->server<br>send | 0x62 | 0x63 | Maid | CUserMaidManager::SendRequest10 | partial | [Send Maid](Packet-Send-Maid) |
| client->server<br>send | 0x68 | 0x69 | MaidCraftItem | CManufactureManager::SendRequest4 | partial | [Send Maid](Packet-Send-Maid) |
| client->server<br>send | 0x2d | 0x2d | Mail | UIMailListDialog::FUN_1419e6410 | partial | [Send Mail](Packet-Send-Mail) |
| client->server<br>send | 0x8d | 0x8e | Mapleopoly | UIBlueMarbleGameDialog::vfunc_28 | partial | [Send<br>Mapleopoly](Packet-Send-Mapleopoly) |
| client->server<br>send | 0x92 | 0x93 | Mastery | UIMasteryDialog::vfunc_28 | partial | [Send<br>Mastery](Packet-Send-Mastery) |
| client->server<br>send | 0xa1 | 0xa2 | Mentor | UIGameMenuDialog::FUN_14193c930 | partial | [Send Mentor](Packet-Send-Mentor) |
| client->server<br>send | 0x39 | 0x3a | MeretMarket | UIMeratMarketDialog::SendRandomSaleRequest | partial | [Send Meret](Packet-Send-Meret) |
| client->server<br>send | 0x81 | 0x82 | MesoMarket | BlackMarketPageMesoSearch::SendMesoMarketMode7 | partial | [Send Meso](Packet-Send-Meso) |
| client->server<br>send | 0xa8 | 0xa9 | Microgame | FUN_140b751b0 | partial | [Send<br>Microgame](Packet-Send-Microgame) |
| client->server<br>send | 0xb1 | 0xb3 | MinimapPing | UIMinimapDialog::SendMinimapPing | partial | [Send<br>Minimap](Packet-Send-Minimap) |
| client->server<br>send | 0xb3 | 0xb5 | MsgBox | — | none | [Send Msg](Packet-Send-Msg) |
| client->server<br>send | 0x3d | 0x3e | MyInfo | UIPCInfoDialog::OnMessage | partial | [Send My](Packet-Send-My) |
| client->server<br>send | 0x98 | 0x99 | NameChange | UIInventoryDialog::FUN_14199b4e0 | partial | [Send Name](Packet-Send-Name) |
| client->server<br>send | 0x63 | 0x64 | NewsNotification | CWebBrowserService::SendNewsNotification | partial | [Send News](Packet-Send-News) |
| client->server<br>send | 0x96 | 0x97 | NexonArena | FUN_140c7e3d0 | partial | [Send Nexon](Packet-Send-Nexon) |
| client->server<br>send | 0x7a | 0x7b | NoticeDialog | UILoginNotice::SendNoticeDialog | partial | [Send Notice](Packet-Send-Notice) |
| client->server<br>send | 0x22 | 0x22 | NpcTalk | UIAllianceQuestDialog::vfunc_28 | partial | [Send Npc](Packet-Send-Npc) |
| client->server<br>send | 0x0 | 0x0 | Null | — | none | [Send Null](Packet-Send-Null) |
| client->server<br>send | 0x2c | 0x2c | Party | CQuestManager::FUN_1416cf980 | partial | [Send Party](Packet-Send-Party) |
| client->server<br>send | 0x6e | 0x6f | PartySearch | CPartyManager::SendMatchPartyMode0 | partial | [Send Party](Packet-Send-Party) |
| client->server<br>send | 0x2 | 0x2 | Patch | CNetworkService::SendPatchFileList | partial | [Send Patch](Packet-Send-Patch) |
| client->server<br>send | 0x67 | 0x68 | PcBangBonus | UIPcBangDialog::vfunc_28 | partial | [Send Pc](Packet-Send-Pc) |
| client->server<br>send | 0x7e | 0x7f | PlatformProtectPacket | — | none | [Send<br>Platform](Packet-Send-Platform) |
| client->server<br>send | 0x7f | 0x80 | PlatformAccountSafe | — | none | [Send<br>Platform](Packet-Send-Platform) |
| client->server<br>send | 0x74 | 0x75 | PlayInstrument | CInstrumentManager::NoteOn | partial | [Send Play](Packet-Send-Play) |
| client->server<br>send | 0x84 | 0x85 | PlayArcade | UIArcadeMainDialog::FUN_140ef7b00 | partial | [Send Play](Packet-Send-Play) |
| client->server<br>send | 0x6 | 0x6 | Pong | CNetworkService::OnPingRequest | partial | [Send Pong](Packet-Send-Pong) |
| client->server<br>send | 0x70 | 0x71 | PotentialAbility | — | none | [Send<br>Potential](Packet-Send-Potential) |
| client->server<br>send | 0x8e | 0x8f | PremiumClub | UIVIPDialog::vfunc_28 | partial | [Send<br>Premium](Packet-Send-Premium) |
| client->server<br>send | 0xac | 0xae | Prestige | UIAdventureLevelDialog::FUN_140ba4960 | partial | [Send<br>Prestige](Packet-Send-Prestige) |
| client->server<br>send | 0x61 | 0x62 | Pvp | UIGuildDialog::vfunc_28 | partial | [Send Pvp](Packet-Send-Pvp) |
| client->server<br>send | 0x29 | 0x29 | Quest | CQuestCompleteCinematicComponent::vfunc_2 | partial | [Send Quest](Packet-Send-Quest) |
| client->server<br>send | 0x58 | 0x59 | Rank | — | none | [Send Rank](Packet-Send-Rank) |
| client->server<br>send | 0x5d | 0x5e | RecallUser | CNetworkService::SendRecallUserReply | partial | [Send Recall](Packet-Send-Recall) |
| client->server<br>send | 0x6f | 0x70 | RecallScroll | UIMessageBox::HandleRecallscrollconfirmButton | partial | [Send Recall](Packet-Send-Recall) |
| client->server<br>send | 0x5 | 0x5 | Reconnect | CReconnectionManagerCli::SendReconnectRequest | partial | [Send<br>Reconnect](Packet-Send-Reconnect) |
| client->server<br>send | 0x7 | 0x7 | ReconnectUnk | COutPacketBuffer::RetransmitClientPackets | partial | [Send<br>Reconnect](Packet-Send-Reconnect) |
| client->server<br>send | 0x3e | 0x3f | RelocateWorld | CNetworkService::FUN_14153b010 | partial | [Send<br>Relocate](Packet-Send-Relocate) |
| client->server<br>send | 0xb | 0xb | RequestTimeSync | CNetworkService::SendTimeSyncRequest | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0xd | 0xd | RequestQuit | CClientPlatformNexonKorea::vfunc_26 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0xf | 0xf | RequestLoadUgcMap | CSceneStateGame::vfunc_1 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x14 | 0x14 | RequestServerList | UICharacterListDialog::vfunc_79 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x15 | 0x15 | RequestItemCreate | UIItemCreateDialog::SendRequestItemCreate | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x17 | 0x17 | RequestItemInventory | CNetworkService::SendRequestItemInventoryMode4 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x18 | 0x18 | RequestItemStorage | FUN_140de31f0 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x19 | 0x19 | RequestItemUse | Unk_Inventory::FUN_140a61db0 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x1a | 0x1a | RequestItemBox | UIItemMultiOpenBoxDialog::vfunc_15 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x1c | 0x1c | RequestItemPickup | CDropItem::SendRequestItemPickup | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x1d | 0x1d | RequestMesoPickup | MyPC::FUN_1415310e0 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x24 | 0x24 | RequestNpcCreate | UINpcCreateDialog::vfunc_28 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x36 | 0x36 | RequestSetCraftMode | MyPC::FUN_14152feb0 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x37 | 0x37 | RequestCube | UIHomeInsideOptionDialog::FUN_140c280d0 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x40 | 0x41 | RequestRide | StateSummon::vfunc_8 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x48 | 0x49 | RequestTaxi | StateCashCall::SendRequest | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x4a | 0x4b | RequestWorldmap | UIWorldMapDialog::SendRequestWorldmapMode0 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x4d | 0x4e | RequestHomeBank | StateHomeConvenient::Finish | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x4e | 0x4f | RequestHomeDoctor | CHomeDoctorCinematicComponent::vfunc_2 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x51 | 0x52 | RequestHome | CSceneStateGame::SendRequestHome | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x52 | 0x53 | RequestReport | UIReportDialog::FUN_141ab9d70 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x54 | 0x55 | RequestMoveEventField | UIWorldMapDialog::FUN_141b5afe0 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x59 | 0x5a | RequestSkipTutorial | — | none | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x5c | 0x5d | RequestAdditionalEffect | UIAdditionalControlDialog::vfunc_28 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x5e | 0x5f | RequestItemEnchant | UIItemEnchantSimulateDialog::vfunc_28 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x69 | 0x6a | RequestUserEnv | UIMyInfoDialog::OnTitleChange | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x6c | 0x6d | RequestMoveField | MyPC::SendRequestMoveFieldMode2 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x78 | 0x79 | RequestPet | TabContentsPetEvolution::OnPetEnchant | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x79 | 0x7a | RequestPetInventory | CPetInventory::SendRequestPetInventoryMode1 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x87 | 0x88 | RequestItemLock | CItemLockManager::SendRequestItemLockMode3 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x9c | 0x9d | RequestTutorialItem | CGuideActionRequestTutorialItem::vfunc_3 | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0xa2 | 0xa3 | RequestSkillBookTree | UISkillBookTreeDialog::RequestTree | partial | [Send<br>Request](Packet-Send-Request) |
| client->server<br>send | 0x44 | 0x45 | ResolvePenalty | CPaneltyResolveCinematicComponent::vfunc_2 | partial | [Send<br>Resolve](Packet-Send-Resolve) |
| client->server<br>send | 0x1 | 0x1 | ResponseVersion | CNetworkService::SendResponseVersion | partial | [Send<br>Response](Packet-Send-Response) |
| client->server<br>send | 0x3 | 0x3 | ResponseLogin | UILoginDialog::FUN_1419e1160 | partial | [Send<br>Response](Packet-Send-Response) |
| client->server<br>send | 0x4 | 0x4 | ResponseKey | CNetworkService::FUN_14153b010 | partial | [Send<br>Response](Packet-Send-Response) |
| client->server<br>send | 0xa | 0xa | ResponseHeartbeat | CNetworkService::OnHeartbeatRequest | partial | [Send<br>Response](Packet-Send-Response) |
| client->server<br>send | 0xc | 0xc | ResponseClientTickSync | CNetworkService::FUN_14153a780 | partial | [Send<br>Response](Packet-Send-Response) |
| client->server<br>send | 0x10 | 0x10 | ResponseFieldEnter | CubeMapInformationService::FUN_1410cf5c0 | partial | [Send<br>Response](Packet-Send-Response) |
| client->server<br>send | 0x1f | 0x1f | Revival | UIRevivalDialog::SendRevivalMode1 | partial | [Send<br>Revival](Packet-Send-Revival) |
| client->server<br>send | 0x41 | 0x42 | RideSync | StateRideeController::vfunc_0 | partial | [Send Ride](Packet-Send-Ride) |
| client->server<br>send | 0x5b | 0x5c | RideConsumeEp | — | none | [Send Ride](Packet-Send-Ride) |
| client->server<br>send | 0x2b | 0x2b | RoomDungeon | UIDungeonRoomInfo::RequestEntry | partial | [Send Room](Packet-Send-Room) |
| client->server<br>send | 0xb0 | 0xb2 | ServerEnter | CNetworkService::SendServerEnter | partial | [Send Server](Packet-Send-Server) |
| client->server<br>send | 0x50 | 0x51 | SetDebugMode | UINpcCreateDialog::vfunc_28 | partial | [Send Set](Packet-Send-Set) |
| client->server<br>send | 0x28 | 0x28 | Shop | UIShopDialog::SendPurchase | partial | [Send Shop](Packet-Send-Shop) |
| client->server<br>send | 0xb6 | 0xb8 | SidePopup | UISidePopupTalk::vfunc_28 | partial | [Send Side](Packet-Send-Side) |
| client->server<br>send | 0x20 | 0x20 | Skill | StateSkill::FUN_1417ecce0 | partial | [Send Skill](Packet-Send-Skill) |
| client->server<br>send | 0x7b | 0x7c | SkillMacro | UISkillCompactControlDialog::SendSkillMacroMode1 | partial | [Send Skill](Packet-Send-Skill) |
| client->server<br>send | 0x64 | 0x65 | SmartRecommendBilling | UISmartRecommendBillingDialog::vfunc_28 | partial | [Send Smart](Packet-Send-Smart) |
| client->server<br>send | 0x83 | 0x84 | SmartPush | CSmartPush::vfunc_5 | partial | [Send Smart](Packet-Send-Smart) |
| client->server<br>send | 0xab | 0xad | SpectateMushtopia | StateObserver::FUN_140ac4c90 | partial | [Send<br>Spectate](Packet-Send-Spectate) |
| client->server<br>send | 0x21 | 0x21 | StateSkill | StateSkill::FUN_1417eb3a0 | partial | [Send State](Packet-Send-State) |
| client->server<br>send | 0x33 | 0x33 | StateConsumeEp | — | none | [Send State](Packet-Send-State) |
| client->server<br>send | 0x34 | 0x34 | StateFallDamage | PCBase::FUN_141676140 | partial | [Send State](Packet-Send-State) |
| client->server<br>send | 0x80 | 0x81 | State | MyPC::SendStateChange | partial | [Send State](Packet-Send-State) |
| client->server<br>send | 0xa9 | 0xaa | StateReact | CReactor::SendStateReact | partial | [Send State](Packet-Send-State) |
| client->server<br>send | 0xa7 | 0xa8 | SuperWorldChat | UISelectSuperWorldChatDialog::FUN_140e8c790 | partial | [Send Super](Packet-Send-Super) |
| client->server<br>send | 0xa5 | 0xa6 | SyncWorld | WorldService::SendSyncWorld | partial | [Send Sync](Packet-Send-Sync) |
| client->server<br>send | 0x65 | 0x66 | SystemShop | UIItemGachaBoxDialog::OnOpenCoinShop | partial | [Send System](Packet-Send-System) |
| client->server<br>send | 0xb5 | 0xb7 | SystemInfo | CNetworkService::OnSystemInfoRequest | partial | [Send System](Packet-Send-System) |
| client->server<br>send | 0x45 | 0x46 | TakeBoat | CTakeBoatCinematicComponent::vfunc_2 | partial | [Send Take](Packet-Send-Take) |
| client->server<br>send | 0x2a | 0x2a | Tombstone | WorldService::FUN_141bc3560 | partial | [Send<br>Tombstone](Packet-Send-Tombstone) |
| client->server<br>send | 0x49 | 0x4a | Trade | CTradeManagerEx::SendTradeMode8 | partial | [Send Trade](Packet-Send-Trade) |
| client->server<br>send | 0x77 | 0x78 | TransferEnchant | UIItemEnchantTransformDialog::OnSubmitTransform | partial | [Send<br>Transfer](Packet-Send-Transfer) |
| client->server<br>send | 0x9f | 0xa0 | TreasureMap | UIItemTreasureMapDialog::SendTreasureMapMode2 | partial | [Send<br>Treasure](Packet-Send-Treasure) |
| client->server<br>send | 0xaa | 0xab | TreeWatering | StateTreeWatering::vfunc_8 | partial | [Send Tree](Packet-Send-Tree) |
| client->server<br>send | 0x2f | 0x2f | Trigger | CGuideActionServerTriggerEvent::vfunc_3 | partial | [Send<br>Trigger](Packet-Send-Trigger) |
| client->server<br>send | 0x8a | 0x8b | Tutorial | CGuideActionClearTutorial::vfunc_3 | partial | [Send<br>Tutorial](Packet-Send-Tutorial) |
| client->server<br>send | 0x38 | 0x39 | Ugc | CSceneStateGame::vfunc_1 | partial | [Send Ugc](Packet-Send-Ugc) |
| client->server<br>send | 0xae | 0xb0 | Ugd | UIGameMakerMainDialog::vfunc_28 | partial | [Send Ugd](Packet-Send-Ugd) |
| client->server<br>send | 0x8f | 0x90 | Unnamed 0x8f | — | none | [Send<br>Unnamed](Packet-Send-Unnamed) |
| client->server<br>send | 0xbe | 0xc0 | Unnamed 0xbe | — | none | [Send<br>Unnamed](Packet-Send-Unnamed) |
| client->server<br>send | 0xbf | 0xc1 | Unnamed 0xbf | — | none | [Send<br>Unnamed](Packet-Send-Unnamed) |
| client->server<br>send | 0xc0 | 0xc2 | Unnamed 0xc0 | — | none | [Send<br>Unnamed](Packet-Send-Unnamed) |
| client->server<br>send | 0xc1 | 0xc3 | Unnamed 0xc1 | — | none | [Send<br>Unnamed](Packet-Send-Unnamed) |
| client->server<br>send | 0x11 | 0x11 | UserChat | UIDebugPacketDialog::OnPacketCount | partial | [Send User](Packet-Send-User) |
| client->server<br>send | 0x12 | 0x12 | UserSync | StateLocalController::vfunc_0 | partial | [Send User](Packet-Send-User) |
| client->server<br>send | 0x26 | 0x26 | Vibrate | WorldService::FUN_141bc3560 | partial | [Send<br>Vibrate](Packet-Send-Vibrate) |
| client->server<br>send | 0x6d | 0x6e | WaitingTicket | UIServerListDialog::FUN_141ad3260 | partial | [Send<br>Waiting](Packet-Send-Waiting) |
| client->server<br>send | 0xb4 | 0xb6 | Wardrobe | UIClosetDialog::OnRenameConfirmed | partial | [Send<br>Wardrobe](Packet-Send-Wardrobe) |
| client->server<br>send | 0xb8 | 0xba | WebScreenshot | CImageHttpClient::SendWebScreenshot | partial | [Send Web](Packet-Send-Web) |
| client->server<br>send | 0xba | 0xbc | Wedding | WeddingManager::OnProposeAnswer | partial | [Send<br>Wedding](Packet-Send-Wedding) |
| client->server<br>send | 0xbb | 0xbd | WeddingBillboard | UIWeddingBillboardDialog::OnLoadComplete | partial | [Send<br>Wedding](Packet-Send-Wedding) |
| client->server<br>send | 0xaf | 0xb1 | WorldChampion | UIWorldChampionRewardDialog::SendWorldChampionMode8 | partial | [Send World](Packet-Send-World) |
