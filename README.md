# AxiomMUD Engine

## LIVE PLAY World - Server: mud.tithrius.us  Port: 4000

## Current Stable Version 07056  - Perm Spell(FS/Sanc) Affects, Perm Damage Aura Affects
## Current Dev Stable Version 07057 - Approval System, Player Creation updates
## Current Dev Working Version 07057
## Current Playable Version v07056

* Java code-base, flat-file data storage.

AxiomMUD is a classic-style, systems-heavy multiplayer text RPG engine built around persistent worlds, dynamic simulation, immersive roleplay mechanics, and modular content creation tools. The engine follows the philosophy of old-school sandbox MUDs while introducing modernized internal systems, cleaner abstractions, and extensible architecture.

The engine is designed to support multiple persistent worlds. Individual worlds, such as the current Tithrius world implementation, are built using the engine's systems for zones, rooms, NPCs, objects, scripts, combat, and environmental simulation.

At its core, AxiomMUD models worlds as interconnected zones and rooms featuring dynamic weather, seasonal changes, lighting systems, scripted events, wandering NPCs, and cross-zone travel. Rooms support environmental effects, directional exits, doors, and layered atmospheric mechanics that influence exploration and gameplay.

The combat system is tick-based and supports melee combat, spellcasting, abilities, status effects, AoE effects, directional attacks, threat management, and reactive combat hooks. Effects are highly modular, allowing buffs, debuffs, room effects, movement restrictions, spell interception, damage reflection, and stat modification through a unified effect framework.

Professions define gameplay identity, with systems supporting spellcasters, martial combatants, and specialized archetypes. The Bard profession uses a unique maintained-song system rather than traditional spellcasting. 

AxiomMUD includes extensive builder and administration tooling:

* World editors
* Zone editors
* Room editors
* Mob and player editors
* Object editors
* Help file systems
* Scripted triggers/events
* Cross-zone exit creation
* Searchable help indexes
* Dynamic mob behavior configuration

NPC AI is behavior-flag driven, allowing mobs to cast spells, sing songs, patrol areas, defend territory, retaliate intelligently, and respond to environmental or scripted conditions.

The Tithrius world built on top of AxiomMUD emphasizes atmosphere, mystery, and immersive exploration rather than purely mechanical progression. Regions such as the Misty Forest, Dagger Hills, and Withering Woods are designed with distinct environmental identities and interconnected lore.

Technically, AxiomMUD is designed as an object-oriented and extensible engine:

* Specialized Objects such as Traps, door Controllers and Messageboards
* Gathering system
* Craft System dependant on Object values
* Spells, Songs, Effects, and Behaviors are modularized
* Tick systems drive persistence and world simulation
* Effects self-register and self-cleanup
* Content is separated from core engine systems
* Architecture supports future worlds, professions, mechanics, and expansions

Overall, AxiomMUD is a modern reinterpretation of classic Diku/Circle-style MUD design philosophy, focusing on systemic cohesion, maintainable architecture, and immersive persistent-world simulation rather than purely combat grinding.

## Please Compile to Run/Play

* `/src/server/Server.java` - Runs the AxiomMUD server that clients connect to. Requires Read/Write permissions for file operations including player saves, world creation/editing, zones, rooms, mobs, objects, and scripts.
* `/src/client/Client.java` - Optional command-line client for connecting and playing through a terminal or IDE console.


## CHANGELOG
	#VERSION: v07.0.56
	#DATE: 2026-11-25
			- Fire Shield and Sanctuary Mob Affects (permanent spell effects)
			- Magic Damage auras (pulsing damage aura)
			- Fixed bug with party invite
	#VERSION: v07.0.55
	#DATE: 2026-11-22
			- Player inventory and bank stack size save/loading
			- Shop buy/sell of item stacks at stacked prices
			- Split coins/<item> command, Organize command
			- Race-based trash loot generation
			- Additional spells
			- Fixed camp/rent bug
	#VERSION: v07.0.54
	#DATE: 2026-11-14
			- Pvrivliege (Imm/Gimm) Command Segregation
				- CommandPermissionRegistry - 
			- System Statistics (sysstat)
			- Expanded Races/Subraces
			- Expanded Magic Damage and Breath types
			- Buildout of Fish/Hunt/Gather/Mine targets
	#VERSION: v07.0.53
	#DATE: 2026-11-14
			- Basic Spell Def CLI		
	#VERSION: v07.0.52
	#DATE: 2026-11-12
			- Room TerrainType-specific movement
				- New TerrainType field in Rooms for movement costs
			- Idle/Timeout Updates
				- Move player to safe room at idle
				- Disconnect player at excessive idle
			- Bank and Buy tweaks for Encumbered (v07.0.32)
	#VERSION: v07.0.51
	#DATE: 2026-11-12
		- Vision/Detection System Overhaul
			- VisionHandler - centralized and cleaned Vision/detection system (moved mob detection out of LookHandler.lookroom)
			- Invisibility, Detect Invisiblity, Detect Magic, Darkvision, Blindsight spells
		- Limited Racial affects/abilities, mostly vision based
		- Fixed bugs in Drink/Sip	
	#VERSION: v07.0.50
	#DATE: 2026-11-01
		- Intro System (learn a players name)
			- Introduce, Forget, Intros - new Player commands
			- Dynamic Charisma based introList size
			- Non-introduced players and mobs use short descriptions
			- Amnesia spell
		- Added roomscript visibility (stat roomscript x)
		- Fixed Combat bug with passive attacks (Second Hit, Double Attack, Dual Wield, Offhand Hit)
		- Barbarian Profession
			- Several new passive abilities
			- Zapping on equipping/using magical items
		- Additional Spells and Abilities
		- Fixed bug with Corpse objects rotting
	#VERSION: v07.0.49b
	#DATE: 2026-09-13
		- CLI editors
			- World editing
			- Zone editing
			- ZoneScripts editing (basic, not fully-featured)
			- Room editing
			- Mob editing
			- Player, minor tweaks
			- Object editing
		- Updated Help Editor for PlayerPrivs	
	#VERSION: v07.0.48b
	#DATE: 2026-09-04
		- Rewrite of Spell System - All spells converted to SpellDefinitions
			- SpellDefinition new class - meta data, actions, msg overrides
			- SpellActionDefition new enum - how the spells operate, relagates to -> SpellManager.execute...
			- SpellMessages new - default message system, msg override support, standardization of spell messages
			- SpellManager update - centralized "brains" for all spells instead of just loader			
		- Fixes/updates to room visuals for spell buffs
		- Additional Help files for spells and systems added	
		- Fixed several issues with Shop system
	#VERSION: v07.0.48a
	#DATE: 2026-09-01
		- Spell Component fields added
			- Worn boolean, Consumed boolean, CastMat enum, objIds list, itemEffects list
		- World-to-World targetting/travel fixed (Construct Interspatial Wormhole)
	#VERSION: v07.0.48
	#DATE: 2026-08-31
		- mob.takeDamage redesigned for before/after effect hooks (simplifies combat/spell system)
		- Witch Profession
			- Sweep ability
			- Existing spell Profession's lists updated for Witch spell
		- Additional Spells build-out for all professions
		- Summon-type spell duration and despawn logic and messaging
	#VERSION: v07.0.47
	#DATE: 2026-08-30
		- Pagination Player Preference
			- On, Off, 0(off)-xxx limit
	#VERSION: v07.0.46
	#DATE: 2026-08-29
		- Calendar System / GameClock Cleanup
		- World-based Calendars
			- Default Calendar values used for World 0 (used for player age)
			- Custom Calendar dayName/monthNames and lengths values used for World 2
		- Player Age - cosmetic, set from World 0's calendar (World 1 "tithrius" uses same values)
			- player birthday message
			- automatic updating of age at login
	#VERSION: v07.0.45
	#DATE: 2026-08-29
		- Mob Breath Attacks - bonus 1d6 magic damage
		- Hunger and Thist affect Movement
	#VERSION: v07.0.44
	#DATE: 2026-08-28
		- Hunger, Thirst and Drunk stats
		- Updated Food and Drink Objects and Logic
		- Updated Save file structure for new Object fields
		- Bless and Corrupt can effect food 
	#VERSION: v07.0.43
	#DATE: 2026-08-25
		- Mob Alignment
		- Equipment "zap" system on alignment change
		- Detect Alignment, Bless and Corrupt, Dispel Good and Evil, Protect From Good and Evil spells
		- AggressivebyAlign flag/logic
		- Update Sleep Trap
		- Minor asethetic tweaks
	#VERSION: v07.0.42
	#DATE: 2026-08-24
		- Mob Gender and Pronouns
	#VERSION: v07.0.41
	#DATE: 2026-08-23
		-Player Privs enum
			- Hardened Privs against other values
	#VERSION: v07.0.40
	#DATE: 2026-8023
		- Mob Moves Field
			- Movement reduction of moves (for players)
			- Movement restrition at <= 0 moves
			- Position-based moves regeneration
	#VERSION: v07.0.39
	#DATE: 2026-08-23
		- Mob Posotion
			- Command Position Restrictions
			- Position-based hp/mp regeneration
	#VERSION: v07.0.38
	#DATE: 2026-80-23
		- Vehicle Objects
		- New EquipSlot - Vehicle
			- done - handleRide, sendMovementMessage, obj.returnStatBlock, load/saveObj (mountType)
	#VERSION: v07.0.37
	#DATE: 2026-08-22
		- Cleanup and consolidation of Multiline Editor code
		- Message Board objects
			- Read, Write, Remove Messages
			- Board messages are multiline for extended player input
	#VERSION: v07.0.36
	#DATE: 2026-8-21
		- Controller objects
		- Minor Code cleanup
			- separated toggleExits logic out of handleToggleExit (script)
			- reusable ZoneUtils.toggleExit, now used in Controller logic and scripted door toggles
		- Minor aestheic tweaks	
	#VERSION: v07.0.35
	#DATE: 2026-8-21
		- Trap objects
		- Several types of Traps (Alarm, acid, blind, explosion, fire, poison, silence)
		- Several setable triggering types (On (player) Enter, On Exit, On Use, On Take)
	#VERSION: v07.0.34
	#DATE: 2026-8-19
		- GatherMat ObjectType added
			-gatherSkill, climate, zone, room flag restrictions
		Fish, Gather, Hunt and Mine skills added	
	#VERSION: v07.0.33
	#DATE: 2026-8-19
		- DUMP RoomFlag log implementd in InteractionHandler
		- Additional aesthetic updates
		- Mob Load Level Jitter (+/-1) at load
		- Fixed Script Parser issue for nested Objects
		- Put Command, puts object in containers-objects
		- Updates to PlayerLoader save/load
			- Player's can now rent/load with nested equipment, inventory and vault (3 layers)
	#VERSION: v07.0.32
	#DATE: 2026-8-16
		- Object Material enum with repairCost, durabilityModifier, weightModifier, valueModifier and wear
		- Active/combat durability loss
			- critical strikes	
		- Object Weight field
			- Take&Movement Encumberance
		- PlayerLoader load/save updated for instanced/copy object durability in Equipment, Inventory and Vault
		- Blacksmith Mob behavior (repair/estimate)
	#VERSION: v07.0.31
	#DATE: 2026-8-12
		- World Rings, 3 messages per day, individual phase rotations
		- WeatherMasking player preference (boolean) as Verbose has other visual uses
		- Bug fixes and tweaks with icon outputs.
		- World and Moon description fields
	#VERSION: v07.0.30
	#DATE: 2026-8-02
		- Crafting System
		- Assemble (no requirements), Cook (req fire in room), Brew and Forge (req fire and craft table)
		- Bug with take/get and NOTTAKE items fixed
		- Expanded Visuals and Aesthetics in various code locations
		- Added icons to Object, Armor, Weapon/MagicDamageHitType enums
		- Removed direct icon's from code, now call GameIcon.XXX.getIcon()
		- Bug fix with Portal-type spells being limited to same Zone
		- Portal-type spell output bugs corrected
	#VERSION: v07.0.29
	#DATE: 2026-6-24
		- Rewrote p.sendMessage to send to mob.sendMessage, which now houses our player check and preferences
		- Rewrote all of the Handlers and Commands to use p.sendMessage instead of return statements so that player prefs always work
		- Expanded Armor,Weapon/DamageHitTypes enums
		- Visual Aesthetic display modes - Timestamp (done), Color default/ansi/none (wip), Icons (wip), immdisplay (wip), verbose (wip)
	#VERSION: v07.0.28
	#DATE: 2026-6-24
		- MobAI cleanup and Organization	
	#VERSION: v07.0.27
	#DATE: 2026-6-23
		- Engine formally named as AxiomMUD
		- WeatherSystem updates and tweaks
			- Expanded climate "biomes" and weather patterns
	#VERSION: v07.0.26
	#DATE: 2026-6-23
		- Zone Hemispheres
			- Effects your Season for weather	
		- Updates/Cleanup to Weather System
			- additional Climate types + dedicated weather (enum updates)	
		- Bug Fix - "edit zone" with no zoneID defaults to current zone's zoneID	
	#VERSION: v07.0.25
	#DATE: 2026-4-26
		- Bard Song system
			- Voice stat (hidden) - charisma * 2 + stamina
			- Sing title.of.song, sing stop, voice commands
			- 10 Songs with various abilities
			- help files for system & songs
	#VERSION: v07.0.24
	#DATE: 2026-3-28
		- Language system
			-Racial language defaults set at creation/load
			-Langauges - list the languages you know and how proficient you are
			-Learn <language> - (at a trainer) can learn a new language
				- langtrainer MobBehaviorFlag (new)
			-Practice <langauge> - (at a trainer) can practice one of their languages and raise its proficiency by a small amount.
			-Speak <language> 
			-letter scramble on lower proficiency
			- passive proficiency growth with hearing diff languages	
			- help files for system & langauges
	#VERSION: v07.0.23
	#DATE: 2026-3-24
		- Changelog system (in-game Listing, add, etc)
			- help files for system
	#VERSION: v07.0.22
	#DATE: 2026-3-22
		- bug fixes and tweaks
		- weather output tweaks
		- "climate" command - handleClimate
		- world build-out
	#VERSION: v07.0.21
	#DATE: 2026-3-22
		- mail system
		- InnkeeperHandler - mail and rent handling at Innkeeper mobs
		- moved handleRent out of GameExitHandler
	#VERSION: v07.0.20
	#DATE: 2026-3-21
		- Sentry behavior, if null/none block all, if specific only blocks that set of directions
	#VERSION: v07.0.19
		- seasons and updated weather system
	#VERSION: v07.0.18
		- ShopKeeper system
		- mob editor updates for shopkeeper
	#VERSION: v07.0.17
		- Zone Script Triggers, zone script editor updates
	#VERSION: v07.0.16
		- mob TreasureValue - coin droppages + gems
	#VERSION: v07.0.15
		- Standardization of Spells and Effects
	#VERSION: v07.0.14
		- Room Editor updates for Zone Exits
		- RoomFlag SHIP - ignores ON_WATER for movement
	#VERSION: v07.0.13
		- ZoneExit work, timed zexits
	#VERSION: v07.0.12
		- some world buildout
	#VERSION: v07.0.11
	#DATE: 2026-1-2
		- hidden doors, door lock/unlock update, doors key by keyword now, not just "door"
	#VERSION: v07.0.10
	#DATE: 2026-1-1
		- Log System
		- quaff - finished, potions target the user/caster
		- use - finished, wands target target, staffs target caster+party
		- recite - finished, scrolls target target
	#VERSION: v07.0.9a
	#DATE: 2025-12-31
		- additional traversal tools with different types of checks
		- save/load of world state (save tick #, all else is calc from that)
		- player backups
		- /shutdown and /restartgame commands (these will backup players)
	#VERSION: v0.7.0.9
		- combatMangaer rewrite, handles combat only, death stuff (reincarnate/nokill checks) put into DeathManager
		- map system, World Map of Tithrius, zone maps for many zones, zone maps update/mark player position on map
		- zone traversal tools to check if zone is navigable from room 0
	#VERSION: v0.7.0.8 
		- loadZone update with traversal and exit checkers
		- exp/level consolidation
		- follow command
		- where command
		- expanded races/subraces
		- charisma stat added
		- spell cast handler fixed to allow target-less spell casting
		- findfamiliar/tamepet... spells using Master/Pet fields
		- Order command for pets and admin to control mobs
		- admin commands
		- Imm/Gimm only communication channel
		- party channel
		- eat/drink commands, hp/mp restore, if poisoned, poison player
		- quaff - to finish, need spells on items
		- use - to finish, need spells on items
		- recite - to finish, need spells on items
		- light, duration is "hourly" not ticks
		- additional spells
	#VERSION: v0.7.0.7 work on Shops/Banks
		- combat manager cleanup
		- exp and leveling cleanup/consolidation
		- corpses are containers, "corpse" containers rot after 3 days and drop contents to room
		- additional help files
		- additional spells
		- Full Moon and Eclipse behaviors
	#VERSION: v0.7.0.6 Zone Scripts! 
		- basic zone script editor - Recall Nodes, Mobs, Objects, Doors - this needs work
		- parse and apply scripts to zones - this works if formatting is ensured
	#VERSION: v0.7.0.5 work object editor, obj file formating, equip/unequip/drop, player inventory work
		- Security Updates - LoginManager/PlayerLoader updated to use password hashing. plaintext password auto-removed/changed to hashpw on next player login/out
		- WorldManager Updates
		- Code Cleanup, unused removed, commene-out code removed
	#VERSION: v0.7.0.4 casting system updates, spell registration/casting by profession, additional spells (cure light, cure serious, cure critical, lifebloom, silence/sonicdamp, poison, transport..), additional help files 
		- SpellRegister, spell register by profession and are only castable by said professions
		- fleshed-out behavior for most roomFlags
	#VERSION: v0.7.0.3 
		- basic mobAI implemented, more spells (track, disarm, double attack, dual wield, flee, fumble, disarm, headbutt, rend, gouge, smite/unholysmite, summon), work on zone scripts, work on Party system
	#VERSION: v0.7.0.2 
		- Zone exits work, work on spell system (heal, fireball, kick, punch, rescue)
	#VERSION: v0.7.0.1 
		- redesign of base structure on game, modularized game systems, work on Zone Exits, help files+editor
	#VERSION: v0.7.0.0 
		- created a Server and Client login system for game, no longer single player game
		- Help files
	#VERSION: v0.6.0.0
		- player objects gone, players are now Mobs
	#VERSION: v0.5.3.6
		- various small updates		
	#VERSION: v0.5.0.8
		- weapons deal damage now, armor provides damage redux now
	#VERSION: v0.5.0
		- introduces zone objects and zoneScript objects (not working)
	



