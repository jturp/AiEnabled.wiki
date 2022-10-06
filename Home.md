# **Chat Commands**
Note: All commands are prefaced with `botai`
### **For Everyone**
* `Fix` - use whenever your bots get stuck to spawn them in front of your current location

### **Debug (admin only)**
* `Debug` - toggles Debug Draw on or off. If on, all bot paths and local map areas will be drawn. Only works server side.
* `Debug 2` - toggles additional map information to be drawn. Toggling this auto-toggles Debug Draw On, but not Off
* `Spawn <role:string> <subtype:string> <name:string>` - spawns a bot 50m in front of the player. Valid roles found below. Subtype is any valid character subtype.

---

# **MES Spawn Profiles**
Check out the [MES Bot Spawn Wiki](https://github.com/MeridiusIX/Modular-Encounters-Systems/wiki/Bot-Spawn) for assistance with creating Bot Spawn Profiles.
### **Bot Character Subtypes**
**Tag:** `[BotType:Value]`
#### **Enemy Bots**
* Space_Skeleton
* Space_Zombie
* Police_Bot
* Ghost_Bot
* Boss_Bot
* Frosty_Zombie
* Any other Character SubtypeId

#### **Friendly Bots**
* Drone_Bot
* Target_Dummy
* RoboDog
* Default_Astronaut
* Default_Astronaut_Female

---

### Bot Roles
**Tag:** `[BotBehavior:Value]`
#### **Enemy Roles**
* Grinder
* Zombie
* Ghost
* Soldier
* Bruiser
* Creature

#### **Friendly Roles**
* Combat
* Repair
* Scavenger

#### **Neutral Roles**
* Nomad
* Enforcer

---

### **Allowed weapon and tool Subtypes by role**
**Tag:** `[ToolSubtypeId:Value]`
#### **RepairBot**
* WelderItem
* Welder2Item
* Welder3Item
* Welder4Item
* NOTE: Modded tools _may_ work as well, but must have type "MyObjectBuilder_Welder"

#### **CombatBot / SoldierBot**
* AutomaticRifleItem
* PreciseAutomaticRifleItem
* RapidFireAutomaticRifleItem
* UltimateAutomaticRifleItem
* SemiAutoPistolItem
* FullAutoPistolItem
* ElitePistolItem
* BasicHandHeldLauncherItem
* AdvancedHandHeldLauncherItem
* NOTE: Modded tools _may_ work as well, but must have MyWeaponType of "Pistol", "Rifle", or "Rocket"

#### **GrinderBot**
* AngleGrinderItem
* AngleGrinder2Item
* AngleGrinder3Item
* AngleGrinder4Item
* NOTE: Modded tools _may_ work as well, but must have type "MyObjectBuilder_AngleGrinder"

#### **ZombieBot / GhostBot / BruiserBot / CreatureBot / ScavengerBot**
* None