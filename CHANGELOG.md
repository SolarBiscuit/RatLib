RatLib Patch Notes
==================

1.2.0
-----
Shared building blocks for village merchants (first used by Some Odd Guys' Vape Dealer):
- ProfessionTrader: a TraderMob that lives like a villager. It has a profession, strolls by day
  near where it spawned, walks home at night, opens doors, flees zombies and illagers, panics when
  hurt and restocks its trades about twice a day.
- ExclusiveProfessions.create(name, workSound): a villager profession with no job site, so no
  villager can take it up. Villagers and zombie villagers that get one anyway (zombie villagers roll
  a random profession) are reset to unemployed. displayName(profession) gives the villager-style name.
- VillageCompanions.register: spawns an extra mob in matching villages as they generate, beside
  the first villager placed, never replacing one. One roll per village, saved per dimension.
- CoinPrices.coinsOr: a coin price that falls back to an item (e.g. gold coins or gold ingots)
  when Rat Currency is absent or disabled.
- Jade: ProfessionTrader merchants show "Profession: <name>" like villagers do (toggle under
  RatLib > Merchant Profession).

Fix: TraderMob now opens its trade screen itself when no TraderMobInteractEvent listener handles
the click. Before, traders only traded when RatRep was installed and they had a faction. Sneaking,
name tags and spawn eggs still pass through.

1.1.0
-----
Shared mob code that FantasticalMobs and Some Odd Guys each carried a copy of now lives here,
plus hooks so one content mod can set rules for another's mobs without depending on it:
- PassiveRegen.register(modId): 1 heart every 30s for that mod's mobs once undamaged for 30s.
- KillCoinDrops.register(modId, roll): coin drops on death, mixed with any coins already
  dropped into at most 5 stacks. rollLogUniform(min, max) gives the usual spread.
- BetterMobCombat.register(modId, toggle): blacklists that mod's mobs in Better Mob Combat
  while the toggle is off.
- TargetRules: cross-mod targeting vetoes (register a rule; mobs call mayTarget).
- SpawnConfigEvents.registerExclusion: a natural-spawn rule that covers every configured mob,
  whichever mod it is from.
- PackSpawnData: per-group state for natural spawn packs.
- CuriosCompat.getStackAt/setStackAt/slotCount/ensureSlotCount: indexed Curios slots and
  extra-slot modifiers for any entity. CuriosRenderLayers.add draws a mob's worn Curios.
- SkinArms (slim vs wide skin arms), cleared with the skin cache on resource reload.
- Advancements.award and Dimensions.isAether helpers.

1.0.11
------
- Spawn policies are now per mod: SpawnConfigEvents.registerPolicy(modId, policy) applies a
  policy only to that mod's mobs. setPolicy is deprecated; it is kept as the fallback for mobs
  whose mod registers none. Before this, a second content mod would replace the first one's
  spawn rules (needed now that the Femboy lives in SomeOddGuys).
- MobConfigs.setRooftopRejectChance(modId, chance) sets the structure-rooftop reject chance
  per mod; the old overload stays as the fallback.
- MobConfigs registration is thread-safe (copy-on-write). Content mods register from their
  constructors, which Forge runs in parallel.

1.0.10
------
- New RecipePreference API: mods can mark recipes that should win by default when several
  recipes match the same crafting grid.
- Polymorph compat: Polymorph's default pick (previously whichever output item id sorted
  first) now honours RecipePreference. Players can still switch to any other recipe.
  Does nothing when Polymorph is not installed.

1.0.9
-----
- SolConfigTabs registration is thread-safe (copy-on-write). Mods register tabs from
  FMLClientSetupEvent, which runs mods in parallel; concurrent registration could crash
  startup or drop a tab.
- HumanoidSkinTextures.invalidateAll() makes every skin set re-list its textures, so
  skins added or changed by a resource pack show up after F3+T instead of needing a
  restart. pickAether now loads before checking for aether skins.

1.0.8
-----
- Fixed stacks larger than 64 (e.g. 100 coins) vanishing when dropped or placed from the
  creative inventory. The server's creative-slot check now allows up to the item's own
  max stack size instead of vanilla's hard 64.

1.0.7
-----
- CoinService gains long-based coin value helpers: tierPaths(), isTierEnabled(),
  unitValue(), tierPath(), copperValue() and mix(copper, maxStacks). All are default
  methods, so existing CoinService implementations keep compiling.
- New CoinMixer turns a copper value into a varied pile of at most N coin stacks.
  Uses long math, so high tiers (netherite = 100^9 copper) no longer overflow.
