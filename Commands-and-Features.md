# Features
* "Fixes" mobspawners by letting them drop mobspawners when destroyed

`To turn this off put mobspawners-have-drops to false in /plugins/SpawnMob/SpawnMob.properties`

* Support for PermissionsEX
* Support for The old permissions
* Support for SuperPerms
* Advanced mob spawning
* Mob kits - Wiki page: [https://github.com/jordanneil23/SpawnMob/wiki/Mob-Kits](https://github.com/jordanneil23/SpawnMob/wiki/Mob-Kits)

`/spawnmob kit`

* Mob killing

`/spawnmob kill`

* Mob spawner changing

 `/mspawn`

# Commands

## Advanced Mob Spawning

* /spawnmob <baby> <mob name>[:<slime size> || ;<mob that is riding>] [amount of mobs] - Spawn mobs

`This syntax is probably confusing, so I'll give some examples:`

`/spawnmob Chicken;Giant 5 will spawn a giant riding a chicken`

`/spawnmob Slime:5 5 will spawn five huge slimes.`

* /spawnmob list - Lists all mobs.
* /spawnmob baby mob - Spawn a baby mob

`You can only spawn baby animals. Ex: Pig, sheep, chicken etc.`

* /spawnmob <baby> <mob> player - Spawn a mob on a players location
* /spawnmob <baby> <mob> mob;player - spawn a mob and make it ride a player. REMOVED IN 3.0, WILL BE RE ADDED
* /spawnmob <baby> <mob> player;mob - spawn a mob and make a player ride the mob. REMOVED IN 3.0, WILL BE RE ADDED
* /spawnmob wolf tamed - Spawn tamed wolves
* /spawnmob wolf mad - Spawn mad wolves
* /spawnmob ocelot tamed - Spawn tamed ocelots
* /spawnmob creeper electric - Spawn electrocuted creepers
* /spawnmob sheep color - Spawn a colored sheep. (Change 'color' to a color.)
* /spawnmob villager <profession> - Spawn a villager with a profession. [[Professions](https://github.com/jordanneil23/SpawnMob/wiki/Mob-List)]
## Mob Kits
* /spawnmob kit <kitname> (amount) - Spawn a specified list of mobs at once

`/spawnmob kit default - should spawn the default mob kit.`

Mob kits get there own page - [https://github.com/jordanneil23/SpawnMob/wiki/Mob-Kits](https://github.com/jordanneil23/SpawnMob/wiki/Mob-Kits)

## Mob Killing

* /spawnmob kill <all || animals || monsters> (radius) - Kill all mob, all friendly mobs, or all hostile mobs

`/spawnmob kill all 10`

`/spawnmob kill animals 50`

`/spawnmob kill monsters 100`

`/spawnmob kill <mobname> <radius> - Kill all of the <mob name> in a radius`

`/spawnmob kill pig 10`

`/spawnmob kill twolf 20 - The ONLY way to kill tamed wolves through this command`

## MobSpawner Changing

* /mspawn <mob name> - Change a mob spawner to the specified <mob name>, must be looking at a mob spawner

`/mspawn pig`

* /mspawn check - Shows the delay and mob the spawner is set to, must be looking at a mob spawner
* /mspawn delay <Any number> - Sets a mob spawners delay, must be looking at a mob spawner

`/mspawn delay -1`

`/mspawn delay 1`

* Right click a mob spawner for the same effect as /mspawn check

There are also many aliases for SpawnMob: `/spawnmob` `/smob` `/sm`