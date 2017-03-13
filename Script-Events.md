These are events that can be responded to by scripts.

*CalculateStats and Skill were coded in, but are commented currently.*

* AttackMonster
* AttackPlayer
* Broadcast
* ~~CalculateStats~~
* CatchFish
* ChopLumber
* ClickPlayer
* Command
* DayTimer
* DropObj
* GetObj
* GuildInvite
* GuildJoin
* GuildLeave
* JoinGame
* JoinMap
* KillPlayer(Killer, Target)
  * When a player kills another player
  * `PlayerDied` will also be called after with `Target`
* Map
* MapClick
* MapSay
* MineOre
* MinuteTimer
* MonsterDie
* MonsterKill
* MonsterSee
* MVMAttack
* MVMDie
* MVMSee
* PartGame
* PartMap
* PlayerDie(Player AS LONG)
  * Occurs whenever a player dies
  * Will also be called after `KillPlayer` in the event of PvP
* PlayerRegen
* PlayerResurrect
* ~~Skill~~
* Spell
* UseObj