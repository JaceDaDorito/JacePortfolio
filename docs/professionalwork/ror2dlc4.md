---
sidebar_position: 1
---

# Risk of Rain 2: Hallowed Concepts

|Studio|Role|Engine|Dates|
|----|----|----|----|
| Dream Toaster LLC |Technical Designer, Level Designer, & Technical Artist| Unity 3D | 2026 |

## Project Summary
Hallowed Concepts is Risk of Rain 2's fourth expansion exploring N'kuhana's influence on Petrichor V.

### [Trailer Link](https://www.youtube.com/watch?v=uttXlVJrgEg)
[![Trailer Link](/img/Hallowed_Concepts_Steam_Banner.png)](https://www.youtube.com/watch?v=uttXlVJrgEg)

## Responsibilities
- Design, implement, and balance a majority of the new Trials.
- Create new systems to pair with the new Trials (Pickup Cleaner Wave, Player Teleport Overrides, Monster Pool Overrides, Player Level Syncing, etc.)
- Create new Levels for the Trials of N'kuhana (Trial of the Conduit & trial intermisson zone).
- Create visual effects for each of the trials.
- Create UX elements for the trials' objectives & "Reckoning" timer.
- Create monster pools using DLC4 content for existing stages.
- Make monster pools for the new DLC4 maps.
- Bug fixes for new levels and trials.
- Prototype an arena for the Echo of Providence fight.  
- Create visual effects & skybox for the Echo of Providence arena.
- Storyboard an initial draft of the Echo of Providence cutscene.

## My Role As A Developer

After Alloyed Collective's release, I was contracted again by Dream Toaster to work on technical design for the next expansion. Unlike DLC3, I wasn't relegated to being a flex developer working on multiple parts of the expansion. I was tasked with designing one of the flagship features of Hallowed Concepts: the Trials of N'kuhana.

### Trials

A Trial of N'kuhana is a form of side content where players are stripped of their items and perform a task. The goal can range from completing an obstacle course to killing several Umbral Commandos. Each trial drops ethereal items so players can power up during the trial. Ethereal items are items that get removed from player inventories after leaving the level. All ethereal items collected during the trial are pooled in the selection of rewards so players can keep one of the items they gathered. Trials also reward the N'tormat and a Page; these are just unique items integral to the expansion's progression.

There are nine trials total that fit into one of three categories: Predation, Mortality, and Survival. I designed and programmed more than half of the trials with them being:

- Trial of the Scavenger's Dream
- Trial of Infernal Greed
- Trial of the Conduit
- Trial of the Lesser Echoes
- Trial of the Abyss

#### Trial of the Scavenger's Dream

Trial of the Scavenger's Dream is a Winnowing of Predation trial where players are required to open chests around the map. The trial spawns Mimics alongside the chests to keep players on their toes. The main game loop of the trial is centered around scouting for chests efficiently and avoiding enemies.

The trial supplies a spread of movement (Paul's Goat Hoof and Energy Drinks) and crowd control items (Squid Polyp, Stun Grenade, and Bundle of Fireworks) to help find chests and suppress Mimics. This is also to disincentivize combat and push players to spend more time finding chests.

I originally had the trial spawn a more even distribution of chests. This eventually shifted towards the 3-4 chest clusters scattered around the map; this shares tech with the Void Seeds in Survivors of the Void. The purpose of the clusters were to maintain the image of a lot of chests in one area while also having some negative space to make navigation more necessary.

Beyond the chest clusters, I wanted the trial to have more nuanced player routing. Thats when I introduced the Rusted Keys and Lockboxes. The intent is to have a secondary objective where players have the possibility of getting a Legendary Item. I wanted players to greed for more loot in exchange for more time spent. The boxes are now present on eight out of nine trials, but they were initially introduced with this trial. 

|![Trial Chest](/img/Trial_Chest.gif)|
|-|

#### Trial of Infernal Greed

Trial of Infernal Greed is another Winnowing of Predation trial that tasks players with making gold. The trial spawns Barrels, Shrines of Blood, and Shrines of Combat to give players a variety of options to make gold. The trial also spawns players with Totems of Avarice: an item that freezes enemies into statues of gold with high potency attacks. Most of the gold players make is sourced from enemy kills, so players are given items to clear enemies quickly.

This trial largely spawns damage items such as Focus Crystals, Ukeleles, and Sticky Bombs. A key damage item that spawns in somewhat static positions are the AtG Missiles. This item is special because having two will guarantee a Totem of Avarice trigger with every missile, rewarding knowledge on how these two items interact with each other. The trial also offers economy items like Ghor's Tomes and Rolls of Pennies. An optional economy item that players can pick up is the Brittle Crown that spawns next to the starting area. The Brittle Crown is an item that rewards gold when dealing damage, but voids gold when taking damage. This item gives confident players another avenue to make gold faster.

|![Trial Gold](/img/Trial_Gold.gif)|
|-|

This is the only trial in the expansion that omits the Rusted Lockboxes. Instead, there is a garunteed legendary chest near the center of the map. The trial tracks held gold in player inventories, so the intent is to sacrifice a large portion of trial progress to get a legendary item.

|![Trial Legendary Chest](/img/Trial_LegendaryChest.png)|
|-|

#### Trial of the Conduit

Trial of the Conduit is a Winnowing of Mortality trial where players are tasked with getting to the end of an obstacle course. Players will need to master their usage of the Ziprails crossing across the course to reach the goal.

When blocking out this course, it was important that the Ziprails had a clear direction they were pointing in. This meant ensuring three things:

1. If there is a fork along a Ziprail, optional paths should run parallel to each other. This is so there aren't any unexpected sharp turns players have to make when hopping from one rail to another. This is also to establish a clear branching visual that players can parse.

|![Trial Conduit 1](/img/Trial_ConduitRail1.png)|
|-|

2. If Ziprails crossed over each other, there should be a reasonable height difference or obstruction between them. This is mostly to keep visual clarity, the path in front of players should be front and center.

//continue here

Like the other Mortality trials, most of the items are catered towards movement (Paul's Goat Hoof, Red Whip, Hopoo Feather, etc.). A portion of these items are placed along the slower paths below the Ziprails so players have some leniency with the platforming. However, there are still items and Rusted Keys along the Ziprails, so players are still incentivised to take the faster route.

Another similarity with the other Mortality trials is the method of how the Rusted Keys are placed. All Mortality trials have three Rusted Keys along the track and three Rusted Lockboxes at the end. When placing the Rusted Keys for each track, I did not want to create a "meta" route to collect each key. Instead, I made about 10+ permutations

#### Trial Systems

The trials were a fairly unique addition to the game. They posed a lot of questions on how they would interface with already existing systems:

- How would the game convey which trial was in effect?
- If players have their main power scaling revoked (items being removed), how would the trials handle player and monster level?
- What would need to be prepared in each trial before players enter the level?
- How would the trial clean up the playing space after goal completion?
- How would the trial teleport living players to an intermission zone after goal completion?
- Would there be breathing room between goal completion and player teleporations to allow last minute item collection? (Ethereal items collected during the trial are pooled in player rewards. Some trials had chests which took tangible time between the chest openning and the player picking up the item.)
- If players have a revive (Dio's Best Friend and Seeker's Revive), how does the game handle player death after trial failure?
- How does the game convey the amount of time left before the trial ends?

These were all questions that arose during development and I created various systems in response.

For conveyance, I made a pop-up that contained the name and objective of a given trial. This pop-up would appear shortly after players loaded into the level, similar to the pop-ups in the Artifact Reliquary. I also created unique HUD elements for Trial of Infernal Greed and Trial of Causality to track objective progress.

|![Trial Popup](/img/Trial_Objective.gif)|![Trial Objective Bar](/img/Trial_Objective_Bar.gif) |
|-|-|

To deal with monster and player balancing, I designed a system that would temporarily override xp levels with fixed values while in a trial. Player and monster levels would resume to their normal previous states when players exit the trial.

|![Trial LVL](/img/Trial_LVL.gif)|
|-|

Since each class of trial shared the same Unity scene, each trial needed its own setup routine. Each routine would need to pick the spread of ethereal items, select director pools for monsters and interactables, toggle scene elements, and control the navigation node graph state. The example below shows the same map, Winnowing of Survival, with two different trials (Trial of the Abyss and Trial of Causality respectively).

|![Trial Abyss](/img/Trial_Abyss_Setup.png)|![Trial Causality](/img/Trial_Causality_Setup.png) |
|-|-| 

The trial clean up routine is lot more straight forward. The sequence is mostly governed by the pulse wave that is emitted the moment the goal is met. The pulse wave served as a dual purpose mechanism that destroyed leftover items and transported (or killed) players. It served as a visual queue for the completion of a trial and gave a gauge for how long it took before a player is teleported. Its "physical" propogation in the world served as an elegant buffer to allow players to gather any nearby items.

|![Trial End Sequence](/img/Trial_EndSequence.gif)|
|-|

I also designed and polished the intermission zone at the end of a trial. I made the skybox, visual effects, portals, level blockout, and general composition of the area. Additionally, I decided to make use of the stained glass textures featured in the expansion's promotional material.

|![Trial Completion Tower](/img/TrialLevel_End_Area.gif)|
|-|

The last bit of visual conveyance I made was the Reckoning Timer. The Reckoning Timer is a HUD element that denotes the amount of time left before players fail the trial. When players aren't in an active trial, the remaining time left is present on the trial entry portal.

|![Trial_Objective_timer](/img/Trial_Objective_Timer.gif)|![Trial Portal](/img/Trial_Objective_Portal.gif)|
|-|-|

I was also responsible for balance changes, visual elements, and bug fixes for all the trials- including the ones I didn't design directly. 

## Miscellaneous Work

Like Alloyed Collective, I was responsible for designing the monster pools for the new maps. I also had a hand in a lot of the map related bug fixes across the board. My time outside the trials was very minimal, but there was one more major content piece I had the honor of being a part of.

## Echo of Providence

I never would have thought that I would have a major part in a boss like this. Despite entering this series with RoR2 in early access, I went back to play the original RoR. I always loved Providence as a character: his lore, presence, and relationships with Mithrix. I loved him even more with the release of Risk of Rain Returns and the game's new introduction cutscene. It was my greatest hope that we were able to present a memorable experience for people that knew Providence.

To start off, I made the arena prototype for Echo of Providence labelled as ``testotherbrother`` internally. This prototype was shipped with the public build of the game and can be accessed via cheats. Here is a fun recreation by spawning the boss on said prototype.

|![Test Arena Provi](/img/TestArena_Provi.gif)|
|-|

After making the prototype, I started work on the level known as Terminal Lucidity (``ultima`` internally). I put together a lot of the art aspects of the level like the water plane and its orange veins. I also came up with the level's english subtitle being "The Last Breath".

I also made the skybox.

|![Ultima Moon](/img/Ultima_Moon.gif)|
|-|

I also wanted Providence to be looking at the moon, so with some help, I pitched the initial storyboard that would become the introduction cutscene.

|![Ultima Providence Cutscene](/img/Ultima_Providence_Cutscene.gif)|
|-|

This was the crown of what I did for this fight and I am happy that it resonated with so many people.