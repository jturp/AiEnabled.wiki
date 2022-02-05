# **Chat Commands**
### **For Everyone**
* `botai Fix` - use whenever your bots get stuck to spawn them in front of your current location

### **Admin Only***
* `botai MaxBots <value>` - sets the max number of bots that can be in the world at any given time. No restrictions.
* `botai Music` - toggles AllowBotMusic on and off
* `botai MaxHuntEnemy <value>` - sets the maximum distance that enemy bots are allowed to hunt. Range between 50 - 1000.
* `botai MaxHuntFriendly <value>` - sets the maximum distance that friendly bots are allowed to hunt. Range between 50 - 1000.
* `botai MaxBulletDistance <value>` - sets the maximum distance projectiles are allowed to travel. Range between 50 - 500.
* `botai EnemyFlight <value>` - sets whether or not enemies are allowed to fly. Does not affect enemies already present. Accepts True or False.

### **Debug***
* `botai debug` - toggles Debug Draw on or off. If on, all bot paths and local map areas will be drawn. Only works in offline mode.
* `botai spawn` - spawns a friendly CombatBot 50m in front of the player

---

# **MES Spawn Profiles**
### **Bot Character Subtypes**
**Tag:** `[BotType:Value]`
#### **Enemy Bots**
* Space_Skeleton
* Space_Zombie
* Police_Bot
* Ghost_Bot
* Boss_Bot

#### **Friendly Bots**
* Drone_Bot
* Target_Dummy
* RoboDog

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

---

### **Allowed weapon and tool Subtypes by role**
**Tag:** `[ToolSubtypeId:Value]`
#### **RepairBot**
* WelderItem
* Welder2Item
* Welder3Item
* Welder4Item

#### **CombatBot / SoldierBot**
* AutomaticRifleItem
* PreciseAutomaticRifleItem
* RapidFireAutomaticRifleItem
* UlitimateAutomaticRifleItem
* SemiAutoPistolItem
* FullAutoPistolItem
* ElitePistolItem
* BasicHandHeldLauncherItem
* AdvancedHandHeldLauncherItem

#### **GrinderBot**
* AngleGrinderItem
* AngleGrinder2Item
* AngleGrinder3Item
* AngleGrinder4Item

#### **ZombieBot / GhostBot / BruiserBot / CreatureBot / ScavengerBot**
* None