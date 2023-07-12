## Combat Moves

Combat Moves are the "Bread and Butter" of TripleA and RISK of Defeat. During this phase, your units can move across the map to fight your enemies and claim their territory. If the territory is unclaimed or undefended, your units will claim that territory without any bloodshed.

When units fight in TripleA and RISK of Defeat, dice are rolled to determine the outcome. We'll go more in depth shortly, but the primary things to remember are that the dice are "6-sided", meaning the lowest result is 1 and the highest result is 6, each unit gets one roll during combat. However, unlike RISK, you want lower rolls instead of higher rolls (ie: 1 is better than 2). Continue reading for this to make sense.

## Primary Statistics

Every unit has the following statistics:
* Attack
* Defense
* Movement
* Hit Points (Hidden Stat)

When you hover over a unit on the board, or while you are purchasing units during the purchase phase, you can see three of these stats listed from left to right: [Attack | Defense | Movement]

The _**ATTACK**_ stat represents the highest roll a unit needs to "hit" an opponent when they are invading a territory. (If a unit has an attack stat of 1, that means the unit must roll a 1 in order to deal damage. If the unit has an attack stat of 3, the unit must roll a 3 or lower to deal damage.)

The _**DEFENSE**_ stat represents the highest roll a unit needs to "hit" an opponent when they are defending a territory. (If a unit has a defense stat of 1, that means the unit must roll a 1 in order to deal damage. If the unit has a defense stat of 3, the unit must roll a 3 or lower to deal damage.)

Units that have an Attack or Defense stat of 0 means that unit will automatically lose fights which require those stats. If a unit has 0 in BOTH stats, they will lose in all fights they are engaged in.

The _**MOVEMENT**_ stat represents the maximum number of territories the unit may move through in a single turn. Ground Units may not move over Sea Zones and Sea Units may not move over Land Territories. Air Units may move over Land Territories and Sea Zones.

Ground Units and Sea Units lose any remaining movement if they enter combat or capture a territory. Air Units can continue moving after combat, but must be within Neutral or Allied territory at the end of your turn _(newly conquered territory does not count)_. You may move units through Allied territory during the Combat Move phase, but not through Neutral Territory.

The _**HIT POINTS**_ stat determines how much damage a unit can take before it is killed/destroyed. There are only two units (excluding Infrastructure) that can take more than one hit without being killed/destroyed: Battleships and Carriers. _(More on damaged Ships and Infrastructure later.)_

## Secondary Statistics

There are also secondary statistics attached to certain units. The most commonly shared statistics will be outlined here, while any secondary stats unique to specific units will be explained in their Unit Overview page.

_**TRANSPORTING COST**_ is a statistic unique to Ground Units. This value determines how much "space" the unit consumes on an appropriate transport vehicle.

_**TRANSPORTING CAPACITY**_ is a statistic that represents how much "space" a vehicle has to transport other units. The total Transporting Cost of the units cannot exceed the Transporting Capacity of a vehicle. When units are successfully loaded into a vehicle, those units will move with the vehicle during movement phases until they are unloaded. _You cannot unload units onto friendly territory (including your own) during the Combat Move phase, and you cannot unload units onto enemy territory during the Non-Combat Move phase._

_**AIR ATTACK**_ is similar to the normal Attack stat but is unique to Air Units and only applies during Air-to-Air combat.

_**AIR DEFENSE**_ is similar to the normal Defense stat but is unique to Air Units and only applies during Air-to-Air combat.

_**SUPPORT ON ATTACK**_ certain units can support other units when they are attacking, increasing the Attack stat of the units that are being supported. Units that have this stat will go into further detail on their Unit Overview page.

_**SUPPORT ON DEFENSE**_ certain units can support other units when they are defending, increasing the Defense stat of the units that are being supported. Units that have this stat will go into further detail on their Unit Overview page.

_**SUPPORT ON ATTACK & DEFENSE**_ certain units can support other units when they are attacking and defending, increasing the Attack and Defense stat of the units that are being supported. Units that have this stat will go into further detail on their Unit Overview page.

> Regardless of the unit supporting or being supported, units can only support one other unit at a time. For example, if there are 3 Infantry, and there's one Artillery unit that gives +1 Attack support to Infantry, only one Infantry unit will have their attack increased to 2, not all of them.

## Combat

To make sure you understand how the combat system works, we'll look at a very basic example. Let's say two infantry units are fighting each other. Infantry units have an Attack Stat of 1 and a Defense Stat of 2. We'll talk more about these stats in a moment.

The flow of combat is as follows:
* Attackers Fire (Roll)
* Defenders Select Casualties
* Defenders Fire (Roll)
* Attackers Select Casualties
* Remove Casualties
* Attackers Decide to "Remain" (continue fighting) or "Retreat" (stop fighting)
>This loop continues until one side loses all of their forces in that territory

Attackers fire first, so a 6-sided die is rolled for our Infantry unit. Let's say he's lucky and gets a 1. That means he hit the enemy! The defenders then select which casualties they take. 

Since the Defenders only have 1 Infantry unit in this example, that unit is the only one available and is automatically selected by the game. However, if there were other units aside from Infantry involved in the fight, the defenders could have chosen a different unit be the casualty instead if it was better for them to lose a different unit. _(The TripleA engine defaults to the statistically optimal units to lose for that round and that round only, not necessarily for long-term strategies or tactics.)_

Now the Defenders get to "return fire" and roll their own 6-sided die. Even though we know that the defenders are going to lose their only unit, the Attackers might lose their unit as well! Infantry have a Defense Stat of 2, meaning they deal damage on a 1 OR 2, meaning they are twice as likely to get a hit as our attacker. For our example, we'll say the Defender got relatively unlucky and rolled a 4. That means the Attacker wins and captures the Defender's territory.

If the Defender rolled a 1 or 2, then the Attacker's Infantry unit would also be removed at the end of the combat round and the Defender would technically win. Even though the Defender lost their unit, they still maintain control of the territory the unit was defending and can reinforce it as long as another enemy doesn't send units to the now undefended territory before the Defender's next turn.

The combat flow gets a little more complicated when certain units get involved, such as Submarines or AA Guns, but generally remains the same as described here. Details on how a unit may impact the flow of combat is described on their respective page.

## Non-Combat Moves

Non-Combat Moves are simply unit movements that do not result in combat. This phase is when you can move units through Neutral territory and unload units onto Allied territory.

Certain units can also do special actions during a Non-Combat Move phase, but those will be explained in their Unit Overview pages.