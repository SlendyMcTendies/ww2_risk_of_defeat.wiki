# 0.3.2 (Unreleased)

## Bug Fixes

### Submarines
* Destroyers now properly disable Submarine Stealth, but Submarines can no longer intercept any sea units by themselves (whether surface vessels or other submarines)

### Surrender System
* Italians now properly transfer unit control to the Russians, Japanese, Americans, Chinese, and British 

# 0.3.1

## Bug Fixes

### Unit Placement
* Fixed Factories not allowing units to be placed

# 0.3.0

## Bug Fixes

### Unit Placement
* Harbors ACTUALLY can't be placed on Landlocked territories anymore
* No buildings can be placed on Pripet Marshes or Himalayas anymore
* No buildings can be placed on 'AirPath' 
> 'AirPath' is a dummy territory not intended to be used in any way and only exists to allow planes to cross the Sahara Desert while preventing ground units from doing so

## Balance Changes

### Economy Rebalance
* The majority of units have had their costs adjusted to reflect relative strength/usefulness

### Strategic Bombers, Battleships, and Aircraft Carriers
* Minor Factories no longer satisfy placement requirements
* Carriers require Airfields to be placed as well

### Factories
* Major Factories are now an upgrade of Medium Factories
* Minor and Medium Factories now cost 30 PU instead of 20
* Major Factories now cost 30 PU instead of 60
* Only 1 Factory per type may be place per territory
> You are able to have 1 Minor Factory, 1 Medium Factory, and 1 Major Factor on a territory.
* You may upgrade a factory, then immediately place its lower tier counterpart on the same territory
> For example, you may upgrade a Minor Factory to a Medium Factory, then immediately build a new Minor Factory on the same territory in the same turn

### Harbors & Airfields
* Only 1 Harbor and Airfield may exist in a single territory (may have one of each, but not two of each anymore)

### Unit Support
* Artillery no longer provides a defense bonus
* Tactical Bombers no longer support Artillery, and now support Fighters with a +1 Defense bonus
* Armor now also provides a +1 Attack and Defense bonus to Infantry
* Artillery and Infantry/Mechanized Infantry have reciprocal support, meaning they provide bonuses to each other when in the same territory

### Artillery Unit
* Attack reduced to 1 (was 2)
* Defense reduced to 1 (was 2)
* Artillery receives a +1 to Attack and Defense if either Infantry, Mechanized Infantry, or Marines are in the same territory (does not stack)
> Artillery requires coordinates to fire effectively, meaning a lack of "spotting" makes it hard to be effective.

### AA Guns
* AA Guns can now be selected as targets for Bombing Raids and die from any bombing damage taken
> However, take note that each AA Gun must individually be selected (creating separate attacks), and AA Guns are able to fire at each individual attack before the aircraft have a chance to deal damage. Also, don't forget that AA Guns cannot fight back against ground targets by themselves - so if there's only AA Guns in a territory, don't send any planes there if you don't have to!

## New Features

### Surrender Political Options
* Military Surrender (if at war)
* Transfer Ownership (if allied and NOT at war)
* Total Surrender (if not allied or at war)
* All surrender options cost 3 Influence to minimize potential abuse of the system

### Bunker Unit
* Costs 50 PU
* Is a building
* Provides +1 Defense to all Ground Units
* Has 40 HP - Disabled at 30 Damage
* Destroyed at 40 damage
* Maximum 1 per territory

## Other Changes

### Updated Flags/Icons
* Flags/Icons now properly reflect the flags of the nation during WW2 
> USA, UK, France, and Italy have had their icons updated. Germany, Russia, China, and Japan have not been changed.

---

# 0.2.1

## Bug Fixes

### Politics
* British properly drain Influence at end of Unit Placement phase

## Other Changes
* British player is now a more distinguishable shade of Orange

---

# 0.2.0

## Bug Fixes

### Infrastructure
* Buildings can no longer be placed on Pripet Marshes or Himalayas
* Harbors can no longer be placed on Land Locked territories

## Balance Changes

### Battleship
* Movement is now 1 (was 2)
* No longer able to transport units
> Equivalent speed and transporting capacity, along with having 2 HP made Battleships a "strictly better" unit than Cruisers for a relatively marginal increase in cost. Now these powerful units are slow to compensate for their power and can no longer transport units for an amphibious assault, firmly returning Cruisers to their multipurpose role.

### Sahara Desert
* The Sahara Desert is now only passable by Aircraft

### Victory Conditions
* Every territory is now a "Victory City" (VC could now be thought of as "Victory _Condition_" points)
* Solo Victory requires 67% of land conquered (152 out of 227 territories)
* Allied Victory requires complete Global Domination by that alliance (227 territories)
> Pripet Marshes and Himalayas are not counted for Victory

## Other Changes
* Removed VC icons from the map

---

# 0.1.4

## Bug Fixes

### Infrastructure
* Buildings no longer participate in combat and therefore can no longer be "killed"

## Balance Changes

### Infantry
* Cost 2 PU (was 3)

### Mechanized Infantry
* Cost 3 PU (was 5)

### Marine
* Cost 3 PU (was 5)

### Submarine
* Cost 8 PU (was 6)

### AA Gun
* Can now be deployed at any building

### Infrastructure
* Buildings take 5 damage when captured

### Map & Territories
* The Sahara Desert is now passable
* Pripet Marshes and Himalayas are now passable for Air Units, Infantry, and Marines

## Other Changes

* The map now has a cleaner look on land territories; "Pro-Axis" and "Pro-Allies" along with other details have been removed due to causing confusion to new players

---

# 0.1.3

## Bug Fixes

### Submarines
* During Non-Combat Moves, Submarines can still move through enemies but non-submarine enemies can no longer move through Submarines.

## Balance Changes

### Fighters
* Attack reduced to 1
* Defense reduced to 1
* Blockade value reduced to 0

### Tactical Bombers
* Attack reduced to 2
* Air Attack reduced to 0
* Blockade value reduced to 1

### Bombers
* Defense reduced to 0

### Battleships
* Blockade value increased to 2

### Blockades
* The Blockade value of a ship now represents a flat PU reduction rather than the number of dice rolled.

### AA Guns
* AA Guns now fire once each, regardless of the number of enemy aircraft present
* AA Guns now have 3 Defense but cannot target Armor or Sea Units
* AA Guns can no longer be captured

## Other Changes
Removed "u" from Armor and Harbor

## Notes
On paper, aircraft were too powerful for Land Battles on their own, particularly Fighters, which were just as strong as Tanks statistically. This left Tactical Bombers in an odd spot where they needed to be with Fighters in order to provide tangible benefits to their existence, but why build a Tactical Bomber when you can just build another Fighter? Fighters now lean heaviest into Air Battles and hold a proper Escort/Search and Destroy role, Tactical Bombers hold a strong Utility role, and Bombers are powerful Disruptors.

Bombers are now (effectively) purely offensive units, which provides a proper counterpart to the AA Gun.

It was far too easy to blockade territories with a single naval or air unit. Now more force is needed to completely stifle a region's production.

Large vessels ignoring Submarines during non-combat moves didn't make sense to me. Submarines can still sneak past each other though.

Capturing AA Guns needed to go. I foresaw the creation of Aircraft exclusion zones that would be completely impenetrable otherwise. However, to compensate, they can now shoot at land units.

---

# 0.1.2

## Bug Fixes
* AA Guns no longer get a "flyover" shot at aircraft attacking their territory

## Balance Changes

### AA Guns
* AA Guns now actually behave like AA Guns ("isAA"=True line added)
* AA Guns now have a Transport Cost of 5 instead of 6
* "Low Luck" is now applied to AA Guns
* AA Guns fire only once per unit instead of up to three times per unit (due to Low Luck implementation)
> See updated AA Gun section for more details

### Aircraft
* Bombers and Tactical Bombers have had their raiding damage drastically reduced:
* * Tactical Bombers deal 1-2 damage each instead of 1-6
* * Bombers deal 2-3 damage each instead of 3-8 

* Fighter and Tactical Bomber Movement is now 3 instead of 4
* Fighter Defense is now 3 instead of 4

* Bomber Movement is now 5 instead of 6
* Bomber Air Attack is now 0
* Bomber Air Defense is now 1

* Tactical Bomber Defense is now 2 instead of 3
* Tactical Bomber Air Defense is now 1

### Infrastructure
* Minor Factories now have 15 HP and can deploy up to 7 Units
* Upgraded Factories now have 20 HP and can deploy up to 10 Units
* Upgraded Factories now cost 20 PU instead of 40
* Major Factories now have 30 HP and can deploy up to 15 Units
* Harbors and Airfields now have 20 HP and can deploy up to 10 Units
* Harbors and Airfields now cost 40 PU to build instead of 20
* Infrastructure repairs now cost 2 PU per damage taken, meaning buildings must effectively be "re-purchased" if at maximum damage.
* All buildings are now disabled when beyond 50% max damage
* AA capabilities removed

### Combined Arms/Support Bonuses
* Artillery provides attack AND defense bonuses to Infantry and Mechanized Infantry
* Tactical Bombers now provide Combined Arms support to Artillery (+1 Attack & Defense)
* Tactical Bombers no longer receive +1 Attack from Armor

### Misc. Balance Changes
* Sea Zones 78, 93, 113, 116, and 123 are now Blockade Zones
* Naval Units may not Non-Combat Move into or through Enemy Controlled Sea Zones anymore (Submarines should still be the exception)

## Other Changes
* Changelog removed from game ".xml" and "notes.html" files
* Updated "Disabled" Infrastructure Icons
* Removed "none" player (will no longer show up on Politics screen)

## Notes
With the hard-coded AA Gun mechanics in TripleA's engine, aircraft had an incredibly easy time knocking out infrastructure while taking effectively 0 losses by abusing the use of "Micro Raids". Micro Raids are still possible but are not nearly as devastating and are far riskier to persistently perform. Taking out infrastructure now requires a more coordinated effort by aircraft and attackers must expect to sustain losses in return.

---

# 0.1.1
_First "Official" BETA Version_

## New Features

### Influence
* Added "Influence" resource to limit the number of Political Actions per turn.
* Added an icon for Influence.
* Starting on Turn 2, Players are allotted 3 Influence each turn. (Unspent Influence is lost.)
* Political Actions cost Influence
* Declaring War costs 1 Influence
* Offering a Ceasefire costs 2 Influence
* Offering an Alliance and Breaking an Alliance costs 3 Influence

### Paratroopers
* Infantry (NOT Marines) can be loaded into Bombers to infiltrate deep into enemy territory, or to join battle from far away.
>Bombers have a Transporting Capacity of 6.

## Balance Changes
* Changed starting units to 10 Infantry.
* Limited the number of Factories, Harbors, and Airfields each player can build per game
* Minor Factory: 10
* Major Factory: 5
>_Factory Upgrades are not limited_
* Harbor: 5
* Airfield: 5
* Infantry Transport Cost reduced from 5 to 3
* Marine Transport Cost reduced from 4 to 3
* Mechanized Infantry Transport Cost reduced from 6 to 5
* Artillery Transport Cost reduced from 6 to 5
* Transport ship Transporting Capacity reduced from 11 to 10
* Battleship and Cruiser Transporting Capacity reduced from 4 to 3

---

# 0.1.0

## Bug Fixes
* Fixed many political message and button errors.
* Fixed Carriers, Battleships, and Bombers not being buildable with Factory Upgrade buildings.
* Fixed missing Continent color on Szechwan.

## New Features
_(None)_

## Balance Changes
* East, Central, and Western United States territories generate 6 PU each instead of 20, 12, and 10.
* Airfield maximum Scramble increased to 5.
* Carriers can now support 3 Air Units instead of 2.
* Carrier Maximum Scramble increased to 2.
* Tactical Bombers can no longer Scramble.
* Airfield and Harbor maximum unit production increased to 5.
* Maximum number of Factories, Airfields, and Harbors per territory increased to 2.
* AA Guns are not longer AA guns for Combat Only.

## Other Changes
Removed useless Map Options.