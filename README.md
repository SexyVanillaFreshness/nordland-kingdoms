# Nordland Kingdoms playbook

Status: 2026-12-23. Section 12 has real NK data. All other numbers come from Tribal Wars (TW). Nordland Kingdoms (NK) is inspired by TW, but it is a different game in beta. Do not trust a number until it is checked in NK.

## 1. Automation status: NOT APPROVED

- NK shows no bot policy (checked 2026-12-23: home, sign-in, register, World rules, Changelog). No rule permits it and no rule forbids it.
- Many games of this type forbid bots.
- Do not run scheduled play until the in-game rules or the developer permit it.
- Record the answer here, with date and source.

| Question | Answer | Source | Date |
|---|---|---|---|
| Can an AI assistant do actions in my account? | Open | | |
| Can an AI assistant read my account on a schedule, with no actions? | Open | | |

## 2. Core loop

1. Production and loot give resources.
2. Resources give troops.
3. Troops give more loot.
4. Noblemen give more villages.

Loot is the main lever. A player who farms all day grows faster than a player who only upgrades mines.

## 3. TW unit data

Speed is minutes for each field. A lower number is faster.

| Unit | Wood | Clay | Iron | Pop | Attack | Def inf | Def cav | Def arch | Speed | Loot |
|---|---|---|---|---|---|---|---|---|---|---|
| Spear | 50 | 30 | 10 | 1 | 10 | 15 | 45 | 20 | 18 | 25 |
| Sword | 30 | 30 | 70 | 1 | 25 | 50 | 15 | 40 | 22 | 15 |
| Axe | 60 | 30 | 40 | 1 | 40 | 10 | 5 | 10 | 18 | 10 |
| Archer | 100 | 30 | 60 | 1 | 15 | 50 | 40 | 5 | 18 | 10 |
| Scout | 50 | 50 | 20 | 2 | 0 | 2 | 1 | 2 | 9 | 0 |
| Light cavalry | 125 | 100 | 250 | 4 | 130 | 30 | 40 | 30 | 10 | 80 |
| Mounted archer | 250 | 100 | 150 | 5 | 120 | 40 | 30 | 50 | 10 | 50 |
| Heavy cavalry | 200 | 150 | 600 | 6 | 150 | 200 | 80 | 180 | 11 | 50 |
| Ram | 300 | 200 | 200 | 5 | 2 | 20 | 50 | 20 | 30 | 0 |
| Catapult | 320 | 400 | 100 | 8 | 100 | 100 | 50 | 100 | 30 | 0 |
| Nobleman | 40000 | 50000 | 50000 | 100 | 30 | 100 | 50 | 100 | 35 | 0 |

What the table tells us:

- Axe has the best attack for each pop (40). Light cavalry has 32.5.
- Light cavalry carries 20 for each pop. Spear carries 25. But light cavalry is 1.8 times faster, so it brings home about 44% more loot for each pop and hour.
- Spear stops cavalry. Sword stops infantry. Use both.
- An army moves at the speed of its slowest unit.

## 4. Start phase

1. Do the tutorial or quests. Take all free resources.
2. Raise wood, clay and iron some levels.
3. Build the barracks. Train spears.
4. Send spears to the nearest barbarian villages. Add 5 to 10 axes as escort when axes are available.
5. Go for light cavalry. TW: HQ 10, Barracks 5, Smithy 5, Stables 3. NK is different: see section 12.
6. Then put stable time into light cavalry. Build the warehouse and farm only when they block you.
7. Keep the troop queue full at all times. An empty queue is lost growth.

Resource balance in the spear phase: wood about 2 levels above clay, clay about 2 levels above iron. After that, upgrade the resource that you lack most.

## 5. Farming

- Start with the nearest villages. Short trips give more loot for each hour.
- Send enough capacity for the expected loot, and not much more.
- Send a scout first if you do not know the target.
- Do not send 1 or 2 spears alone. The basic defense of an empty village can kill them.
- Good targets: barbarian villages and inactive players with no growth.
- Do not attack a growing player without a scout report.
- Record each target: coordinates, distance, last loot, wall level, last loss.

Travel time = distance in fields x unit speed / (world speed x unit speed factor).

## 6. Combat modifiers in TW

| Modifier | Effect |
|---|---|
| Luck | Random, from -25% to +25%. Plan for -25%. |
| Morale | Attack is weaker against a much smaller player. Maximum is 100%. |
| Wall | Raises basic defense and troop defense. |
| Night bonus | Defender gets +100%, usually 00:00 to 08:00. Only on some worlds. |

Use the simulator before each large attack, if NK has one.

## 7. Full village types in TW (about 20,000 pop)

| Type | Troops |
|---|---|
| Offense | 6,000 axe, 3,200 light cavalry, 220 ram, 10 catapult |
| Defense | 4,100 spear, 8,200 sword, 8,200 archer |

Do not mix offense and defense in one village after the start phase.

## 8. Conquest

- A village starts at loyalty 100. Each successful noble attack removes 20 to 35.
- More noblemen in the same attack do not remove more loyalty. Send separate attacks.
- Four attacks remove 110 on average. That is usually enough, but not always. Five attacks are always enough from loyalty 100.
- Loyalty goes up again by about 1 point each hour, multiplied by world speed.
- A conquered village starts at loyalty 25. Send support immediately after the last noble.

Sequence: scout, clear with a full offense, send the nobles close together, send support.

Fakes hide the real attack. They make the enemy divide the defense.

## 9. Defense

1. Read the travel time of the attack. It shows the slowest unit. A nobleman is the slowest unit.
2. Dodge: move troops out before the attack lands, and spend the resources.
3. Snipe: land defense after the clearing attack and before the first noble.
4. Backtime: land an attack a moment after the enemy troops come home.
5. Raise the wall early. It is a cheap protection against small raids.
6. Join a kingdom with active neighbors. Support from others wins wars.

## 10. When to visit next

For each resource:

- Time to afford = (cost - stock) / production for each hour
- Time to full = (warehouse capacity - stock) / production for each hour

Next visit = the earliest of these times:

1. The last resource needed for the next build is available.
2. The first resource fills the warehouse.
3. The build queue or a troop queue is empty.
4. The farming troops are home.
5. An enemy attack lands (visit before this time).

## 11. Still to measure in NK

- Unit stats, unit speed for each field, and carry capacity
- Stable level that opens light cavalry
- Morale formula and luck range
- Loyalty loss and recovery
- Number of build queue slots
- Whether rebels grow

## 12. NK data (read from the game, 2026-12-23)

### World

| Item | Value |
|---|---|
| Speed / unit speed | x2 / x1 |
| Beginner protection | 5 days |
| Mine bonus, new village | x2 to day 3, x1.5 to day 5, x1.25 to day 10 |
| Rebels near a new village | Recruit no troops until the village is 10 days old |
| Raid on rebels | Does not end protection |
| Attack on a player | Ends protection. Mine bonus drops to x1.25 |
| Night watch | 23:00 to 08:00 UTC (00:00 to 09:00 Swedish winter time). Defenders x1.5. Rebels do not get it |
| Morale | On |
| Fake limit | 1% of the attacker's points |
| Seasons | About 7 days each. Winter marches 10 to 30% longer. Summer marches 5 to 15% shorter |
| Army recall | Within 5 minutes |
| Every fifth mine level | A bigger step up |
| Win condition | None |
| Players | 8 |

### Building requirements

| Building | Needs |
|---|---|
| Blacksmith | HQ 5, Barracks 3 |
| Marketplace, Wall | HQ 5 |
| Workshop | HQ 10, Blacksmith 10 |
| Stable | HQ 10, Barracks 5, Blacksmith 10 |
| Manor | HQ 25, Blacksmith 20 |

### Units

| Unit | Needs | Cost (lumber, clay, iron, food) |
|---|---|---|
| Spearman | Barracks 1 | 40, 25, 15, 1 |
| Swordsman | Blacksmith 1 | Not shown yet |
| Axeman | Blacksmith 5, Barracks 5, research | Not shown yet |
| Spy | HQ 10, Barracks 5 | Not shown yet |

Other units: light cavalry, heavy cavalry, ram, trebuchet, noble.

### Capacity

- Warehouse: level 1 = 1,080, level 2 = 1,280
- Farm: level 1 = 100, level 2 = 303
- Clay pit, before the bonus: level 1 = 60/h, level 2 = 67/h

### Rebel targets from (91|99)

| Target | Distance (fields) |
|---|---|
| (92\|97) | 2.2 |
| (94\|100) | 3.2 |
| (87\|99) | 4.0 |
| (88\|95) | 5.0 |
| (86\|97) | 5.4 |

### Key dates, if the village started with its protection

| Event | UTC |
|---|---|
| Mine bonus x2 ends | 2026-12-26, about 10:27 |
| Protection ends | 2026-12-28, about 10:27 |
| Mine bonus ends, rebels can recruit | 2027-01-02, about 10:27 |

### NK start plan

1. Train spears and raid all five rebels until 2027-01-02. They have no new troops until then.
2. Raise lumber, clay and iron to level 5 while the mine bonus is high.
3. Raise the farm to level 2 before food blocks the spears.
4. HQ 5 and Barracks 3, then Blacksmith and Wall.
5. Have defense and a wall ready before 2026-12-28.
6. HQ 10, Barracks 5, Blacksmith 10, then Stable.
7. Do not attack a player during protection.

## Sources

- NK data: in-game pages World rules, Changelog, Headquarters, Barracks, Warehouse, Farm, Clay Pit, Map
- Units: https://support.innogames.com/kb/TribalWars/en_DK/1185
- Loyalty: https://support.innogames.com/kb/TribalWars/en_DK/1204 and /1203
- Morale: https://support.innogames.com/kb/TribalWars/en_DK/1194
- Simulator and luck: https://support.innogames.com/kb/TribalWars/en_DK/1199
- Night bonus: https://support.innogames.com/kb/TribalWars/en_DK/1201
- Basic defense: https://support-admin.innogames.de/kb/TribalWars/en_DK/1195
- Start guide (Karmalot, player opinion, old): https://tribalwarshintsandtips.blogspot.com/2011/02/guide-by-karmalot.html
- Village types (player opinion): https://tw-pocket-bible.pages.dev/
- Timing: https://tribalwarsspeed.yolasite.com/timing.php
