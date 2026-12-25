# Nordland Kingdoms playbook

Status: 2026-12-23. Section 12 has real NK data. All other numbers come from Tribal Wars (TW). Nordland Kingdoms (NK) is inspired by TW, but it is a different game in beta. Do not trust a number until it is checked in NK.

## 1. Automation status: APPROVED

- The account owner asked the NK developer about this use case. The developer said yes. Reported by the account owner on 2026-12-23.
- The World rules page has no bot policy (checked 2026-12-23).
- If the developer changes the answer, stop scheduled play.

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

- Cavalry, siege and noble stats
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
| Seasons | About 7 days each. Winter marches 10 to 30% longer. Summer marches 5 to 15% shorter. Wet summer (read 2026-12-25): marches 5% faster, mines 10% more output |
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
| Swordsman | Blacksmith 1 | 40, 25, 50, 1 |
| Axeman | Blacksmith 5, Barracks 5, research (1,400 / 700 / 900, 2 h 15 min) | Not shown yet |
| Spy | HQ 10, Barracks 5 | 80, 30, 20, 1 |
| Ram | Workshop 1, research (3,100 / 1,800 / 2,600, 6 h) | Not shown yet |
| Trebuchet | Blacksmith 12, Workshop 5, research | Not shown yet |
| Light cavalry | Stable 3, research (2,400 / 1,600 / 3,500, about 5 h) | 135, 90, 200, 4 |
| Heavy cavalry | Blacksmith 15, Stable 5, research | Not shown yet |

| Unit | Speed (min per field) | Attack | Defense | Carry |
|---|---|---|---|---|
| Spearman | 20 | 5 | 20 | 30 |
| Swordsman | 25 | 15 | 30 | 20 |
| Axeman | 21.7 | 30 | 5 | 15 |
| Spy | 10 | 1 | 1 | 0 |
| Light cavalry | 11.7 | 100 | 30 | 75 |

The spearman is the best early raid unit: highest carry and lowest cost.

Other units: light cavalry, heavy cavalry, ram, trebuchet, noble.

### Capacity

- Warehouse: level 1 = 1,080, level 2 = 1,280
- Farm: level 1 = 100, level 2 = 303
- Clay pit, before the bonus: level 1 = 60/h, level 2 = 67/h

### Marketplace (page: /game/market, offers: /game/market/offers)

- Needs HQ 5. Costs 160 lumber, 135 clay, 100 iron, 10 food. Gives 31 points.
- Level 1 has 2 merchants, 1,000 resources each.
- Offered resources leave the village when the offer is posted. Withdraw is possible.
- Neither side of an offer can be more than 2 times the other.

### Rebel targets from (91|99)

| Target | Distance (fields) |
|---|---|
| (92\|97) | 2.2 |
| (94\|100) | 3.2 |
| (87\|99) | 4.0 |
| (88\|95) | 5.0 |
| (86\|97) | 5.4 |
| (96\|96), id 2, 219 points | 5.8 |
| (96\|102), id 32 | 5.8 |
| (96\|93), id 14, 179 points | 7.8 |
| (101\|98), id 11, 188 points | 10.0 |

Map with a center: `/game/map?x=98&y=95`. More rebels, ids not confirmed: (99\|99), (96\|91), (102\|99), (102\|92), (99\|104), (101\|103).
Do not raid: (97\|95) Jonathan Linden, (97\|99) Keeday, (100\|99) SirJohn. These are players.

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

## 13. Progression plan (research 2026-12-23)

The guides are for TW and are mostly old player opinions. The payback times use NK numbers.

### Payback time

| Investment | Cost | Gain per hour | Payback |
|---|---|---|---|
| Spearman on (92\|97), full loads | 80 | 20 | 4 h |
| Spearman on (87\|99), full loads | 80 | 11 | 7 h |
| Clay Pit 4 to 5 | 381 | 60 | 6 h |
| Lumber Mill 5 to 6 | 459 | 30 | 15 h |

The mine gains include the x2 start bonus. They fall when the bonus falls. A level that is a multiple of 5 is much better than the others.

### Limit of the rebels (measured 2026-12-23)

An empty rebel with 82 points makes only about 30 loot per hour (63 in 128 minutes at (94|100)). Most of the loot is the stock from before the first raid. So: empty the first stock of each rebel, then return only after some hours. Rebels with about 195 points can make more; this is not measured yet. (93|101) had no troops.

### Phases

| Phase | Goal | Move on when |
|---|---|---|
| 1. Spear raids | 40 to 120 spearmen, iron mine to level 5, barracks never idle | Loads are not full on all five rebels |
| 2. Before protection ends (2026-12-28) | HQ 5, Barracks 3, Blacksmith, Wall, swordsmen | Wall and defenders are ready |
| 3. Mines | Mines to 10, because each fifth level is a big step | Troop queue stays full |
| 4. Cavalry | HQ 10, Barracks 5, Blacksmith 10, Stable | Light cavalry replaces spearmen as raiders |
| 5. Expansion | Full offense, HQ 25, Blacksmith 20, Manor, first noble | |

### Rules

- Raid the nearest target while its loads are full. Go farther only when loads drop.
- Send larger groups if a target causes losses.
- Do not delay troops for a mine upgrade. Use the resources that remain.
- Upgrade the warehouse only when a resource comes near its limit.
- Do not build the hiding place now. Protection does the same work.
- Build the wall shortly before protection ends, not now.
- Raise iron before the cavalry phase. TW cavalry uses much iron.
- Watch neighbors for no growth. An inactive player can become a target after protection, if the account owner approves.
- Do not take a second village before both villages can be defended.

## 14. Long-term plan (2026-12-25)

The account owner wants this plan kept, but adapted to what happens. It is a guide, not a fixed order. The army sizes are estimates. If a report, an attack or new game data does not agree with the plan, change the plan and write the reason in LOG.md. The limits in CLAUDE.md do not change.

| When (UTC) | Goal | Troops |
|---|---|---|
| Now to 2026-12-28 10:27 | Use the protection time | About 40 light cavalry, 100 swordsmen |
| 2026-12-28 to about 2027-01-02 | Defend and grow | Cavalry raids, infantry stays home |
| From 2027-01-02 | Build the offense | Axemen, more cavalry, rams, spies |
| Later | Second village | HQ 25, Blacksmith 20, Manor, nobleman |

### Troops

- Light cavalry become the main raiders. Spearmen continue to raid until the cavalry can replace them, then they defend.
- Swordsmen are for defense. Axemen are for battles, not for loot.
- From 2027-01-02, nearby rebels can recruit. Send a spy or a small test group first.

### Defense

- Continue the wall.
- From 2026-12-28, keep most infantry at home. Spend resources before long gaps.
- Large attack: move the troops out and spend the stock.

### Attack on a player

Not before 2026-12-28 10:27. After that, all of these must be true:

1. The home guard stays home during the attack.
2. A spy report shows a win with bad luck.
3. The target is near, weak, and has no growth for 2 days or more.
4. The attack lands between 08:00 and 23:00.
5. The account owner approves that player.

First candidate to watch: Jonathan Linden (97|95), 255 points on 2026-12-24. Check the points again. Do not attack without approval.

### When to change the plan

- A player attacks or spies on us: put defense first.
- Rebel loads drop: train fewer raiders and build more mines.
- A raid loses troops: stop raids on that target and scout it.
- The game rules or unit data are different from this file: use the game data.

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
- Start guide (StayingActive): https://theroadtotribalwars.blogspot.com/2011/02/startup-guide-by-stayingactive.html
- Start guide (lardingd): https://theroadtotribalwars.blogspot.com/2011/02/guide-to-tribalwars-by-lardingd.html
- Start guide (The United Legion): https://theunitedlegion.blogspot.com/
- Second village: https://support.innogames.com/kb/TribalWars2/en_DK/1534
