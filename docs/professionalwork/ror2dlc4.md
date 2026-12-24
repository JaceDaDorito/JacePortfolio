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

Trial of the Conduit is a Winnowing of Mortality trial where players are tasked with getting to the end of an obstacle course. Players will need to master their usage of Ziprails to reach the goal. 

|![Trial Conduit ](/img/TrialLevel_Conduit.gif)|
|-|

The Ziprails are pathways that players can interact with that turns them into a ball of energy and transmits them along a static direction. It is important that all the Ziprails in this trial are readable and don't require sudden camera movements. This meant ensuring that Ziprails branched clearly and didn't snap in unexpected directions. In the screenshot below, the paths branch by running each Ziprail parallel to each other. Each Ziprail will then branch off creating a readable path the player can take.

|![Trial Conduit 1](/img/Trial_ConduitRail1.png)|
|-|

I wanted to take advantage of a unique property of the Ziprails that doesn't get used in DLC3: if the rider collides with a wall they get knocked out of the Ziprail. I wanted a hazard that would periodically block Ziprails so players need to either time their traversal or use character kits to get around it. I also wanted this hazard to have snappy time windows that allow players to pass. This design idea is what inspired me to program the rotating jigsaw cubes scattered around the course.

|![Trial Conduit Cubes](/img/Trial_Conduit_Cubes.gif)|
|-|

Each cube can rotate independently from each other while also having different timings and rotations. This allowed me to define unique rotation sequences for each cube. Despite the system allowing for a diverse set of actions for each cube, I made sure to keep the timings of certain cubes aligned to keep the race consistent. To telegraph the direction and timing of each rotation, I made each cube rattle before rotating. This was loosley inspired by the Thwomps and  Bomps in Super Mario Galaxy.

Despite this system being designed for the jigsaw cubes, it could be applied to any level object like this hollow pillar.

|![Trial Conduit Pillar](/img/Trial_Conduit_Pillar.gif)|
|-|

With the introduction of these hazards, there came a unique problem: how do we allow players to stall in the middle of a Ziprail sequence? Creating a long string of Ziprail jumps ending with a jigsaw cube can result in disjointed level flow. Depending on when a player enters the initial Ziprail, the cube can be in an unfavorable rotation state by the time said player reaches it. There needs to be breathing room before the jigsaw cube to give players a chance to clearly time their jumps.

|![Trial Conduit Scenario](/img/Trial_Conduit_Scenario1.png)|![Trial Conduit Scenario Explaination](/img/Trial_Conduit_Scenario2.png)|
|-|-|

I did break up some of the Ziprail paths with occassional platforms, but I wanted some paths to feel like a commitment to a long sequence of Ziprail platforming. As an experiment, I set a Ziprail to have a speed of 0 to see what would happen. The result was a Ziprail that locked the rider but still allowed them to jump out in any direction. That was when the horizontal bars were born.

|![Trial Conduit Horizontal Bar](/img/Trial_Conduit_Horizontal_Bars.gif)|
|-|

The horizontal bars opened up a lot of level design opportunities because it allowed players to stall while also not giving solid ground. This is significant because a player falling off the course will not result in them respawning on the horizontal bar. It also allows players to see and jump directly below them.

|![Trial Conduit Rail 2](/img/Trial_ConduitRail2.gif)|
|-|

Like the other Mortality trials, most of the items are catered towards movement (Paul's Goat Hoof, Red Whip, Hopoo Feather, etc.). A portion of these items are placed along the slower paths below the Ziprails so players have some leniency with the platforming. However, there are still items and Rusted Keys along the Ziprails, so players are still incentivised to take the faster route.

Another similarity with the other Mortality trials is the method of how the Rusted Keys are placed. All Mortality trials have three Rusted Keys along the track and three Rusted Lockboxes at the end. When placing the Rusted Keys for each track, I did not want to create a "meta" route to collect each key. I also wanted it to be possible to collect all three keys without backtracking or getting lucky. Instead, I made over 10 permutations of key placements for each race. Each key is either:

1. In line of sight from the beginning of the race or the previous key.
2. In a set position that can be determined based on the absence of a key.
3. In spots along a path that can be checked efficiently.

The intent is to create a binary decision making system based on what the player knows and sees.
|![Trial Conduit Key 1](/img/Trial_Conduit_Key1.png)|![Trial Conduit Key 2](/img/Trial_Conduit_Key2.png)|
|-|-|

#### Trial of the Lesser Echoes

Trial of the Lesser Echoes is a Winnowing of Survival where players are tasked with killing a horde of Umbral Commandos. Since the goal is a straightforward combat encounter, the trial gives damage items like Ukeleles and AtG Missiles to kill enemies quickly. The trial also gives Wax Quails and Chronobaubles to deal with a specific type of Umbral Commando that spawns in this trial.

The main challenge when designing this trial is creating an engaging pool of enemies with just Commandos. There are five different types of Commandos that spawn in this trial, each with their own behaviors, items, and skill loadouts. A lot of the tech to make the different loadouts was reused from the already existing Twisted Scavengers in A Moment Whole.

##### "Lesser" Umbral Commando

|![Lesser Commando](/img/Umbras_Lesser.png)|
|-|

The Lesser Umbras are the trial's "fodder" enemy type. They are a means to trigger item effects and rack fast kill counts. They have no items and have no secondary ability, making them easier to approach. They will also try to remain in an ideal range against a targeted player and will roll away if they come too close.

##### "Hornet" Umbral Commando

|![Hornet Commando](/img/Umbras_Hornet.png)|
|-|

The Hornet is an aggressive variant of an Umbral Commando that will find opportunities to get close and fire a shotgun blast. They will either fire their shotgun after sliding or after getting close enough to the target. Once the Hornet reaches low health, they will retreat and attempt to heal. However, their Gnarled Woodsprite reveals their position whilst invisible.

##### "Monarch" Umbral Commando

|![Monarch Commando](/img/Umbras_Monarch.png)|
|-|

The Monarch is the trial's flying enemy type that will rain grenades from above. They make use of their Milky Chrysalis to stay in the air and are the only Umbra to use aerial pathfinding. These enemies are designed to diversify the playing field of the enemy composition, diverting player attention to the sky. They also come equipped with a Chronobauble to apply a slowing debuff whenever a player is hit. They can quickly cause chaos due to the debuff, making them a priority target.

##### "Silly" Umbral Commando

|![Silly Commando](/img/Umbras_Silly.png)|
|-|

The Silly Umbras are designed to scare players. The Fuel Array that they are equipped with is primed to explode once they have half of their health remaining. These enemies are nothing notable before the Fuel Array is primed, only shooting shotgun bursts occassionally. However, once the Umbra is half health, they become the most aggressive target in the Trial; they do nothing but aggressively run down the nearest player in order to take the target down with them. The Umbra is also equipped with Energy Drinks and Rose Bucklers, making them faster and more defensive while sprinting. These enemies are especially dangerous paired with the Monarchs since players can be slowed down as the Silly Umbra is exploding. This Umbra is the reason why the trial provides Chronobaubles and Wax Quails: to allow players to outrun them. The Umbra is also cursed with a Hex of Acceleration, making it difficult for them to take sharp turns. The explosion from the Fuel Array can also be beneficial to players because it also kills any surrounding Umbras.

|![Silly](/img/Trial_Umbra_Explode.gif)|
|-|

##### "Summoner" Umbral Commando

|![Summoner Commando](/img/Umbras_Summoner.png)|
|-|

The Summoners are a tankier Umbra that focuses more on supporting other Umbras. They spawn with Mercurial Rachis: an item that spawns zones that gives a damage buff to all targets within them. The player can take advantage of these zones to deal more damage, but it is hard to stay in a small space against a horde of enemies that have hitscan attacks. The Umbra also has no skills that they can use. The Umbra's only means of direct damage is running into players with their Volcanic Egg equipment.

#### Trial of the Abyss

The last trial I primarily designed was Trial of the Abyss, another trial in Winnowing of Survival. This trial mainly focuses on the Ritual Helmet item given to players at the start of the trial. This item allows users to run into enemies and send them flying in the direction of impact. The goal of this trial is to kill enemies by knocking them off the map.

The environment and lighting of the map is a lot darker in this trial compared to the other trials under Winnowing of Survival. The central theme of this trial is to "feed the fog" that is encasing map. The fog is not just flavor, it shows the bounds of the map where enemies are killed. It creates a diagetic "soccer goal" that players can immediately understand. It also creates a visible cutoff with any geometry that stretches into the fog, making the boundaries a lot more obvious near the top most parts of the map.

|![Trial Abyss Fog](/img/Trial_Abyss_Fog.png)|
|-|

To enforce the visual thematics of the trial, I made a large blast effect play whenever an enemy is successfully killed out of bounds. This is especially helpful when an enemy is killed below the map, players can see a ray of light indicating a successful kill.

|![Trial Abyss Kill](/img/Trial_Abyss.gif)|
|-|

To aid in racking more kills quickly, the trial also introduces these green flame pillars that are scattered around the playing field. These pillars are jump pads that launch a target directly upward into the blast zone roof. These pillars opened more opportunities to score more kills by not requiring players to carry enemies to the edge of the map. These pillars are also intentionally placed on common player routes, over chasms, and in cramped spaces. The intention is to allow for some kills to occur accidently, not only improving player feel but also teaching players how they work and how they can be beneficial.

|![Trial Abyss Pillar](/img/Trial_Abyss_Pillar.gif)|
|-|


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

The last bit of visual conveyance I made was the Reckoning Timer. The Reckoning Timer is a HUD element that denotes the amount of time left before players fail the trial. When players aren't in an active trial, the remaining time left is present on the trial entry portal.

|![Trial_Objective_timer](/img/Trial_Objective_Timer.gif)|![Trial Portal](/img/Trial_Objective_Portal.gif)|
|-|-|

I was also responsible for balance changes and bug fixes for all the trials- including the ones I didn't design directly. 

#### Trial Completion Tower

I designed and polished the intermission zone that players get teleported to at the end of a trial. I made the skybox, visual effects, portals, level blockout, and general composition of the area. Additionally, I decided to make use of the stained glass textures featured in the expansion's promotional material.

|![Trial Completion Tower](/img/TrialLevel_End_Area.gif)|
|-|

I intentionally designed the intermission area to silently urge players to enter another trial. The gong used to enter another trial is closer to the central platform, making it one of the first objects players can interact with in their immediate vicinity. The exit portal is along a longer, disjointed road. The intent is to make the gong the object players are most likely going to interact with first.

|![Trial End Overhead](/img/Trial_End_Overhead.png)|
|-|

## Miscellaneous Work

Like Alloyed Collective, I was responsible for designing the monster pools for the new maps. I also had a hand in a lot of the map related bug fixes across the board. My time outside the trials was very minimal, but there was one more major content piece I had the honor of being a part of.

## Echo of Providence

I never would have thought that I would have a major part in a boss like this. Despite entering this series with RoR2 in early access, I went back to play the original RoR. I always loved Providence as a character: his lore, presence, and relationships with Mithrix. I loved him even more with the release of Risk of Rain Returns and the game's new introduction cutscene. It was my greatest hope that we were able to present a memorable experience for people that knew Providence.

To start off, I made the arena prototype for Echo of Providence labelled as ``testotherbrother`` internally. This prototype was shipped with the public build of the game and can be accessed via cheats. Here is a fun recreation by spawning the boss on said prototype.

|![Test Arena Provi](/img/TestArena_Provi.gif)|
|-|

After making the prototype, I started work on the level known as Terminal Lucidity (``ultima`` internally). I put together a lot of the art aspects of the level like the water plane and its orange veins. I also came up with the level's english subtitle: "The Last Breath".

I also made the skybox.

|![Ultima Moon](/img/Ultima_Moon.gif)|
|-|

I also wanted Providence to be looking at the moon, so with some help, I pitched the initial storyboard that would become the introduction cutscene.

|![Ultima Providence Cutscene](/img/Ultima_Providence_Cutscene.gif)|
|-|

These art contributions were the crowns of what I did for this fight and I am happy that they resonated with so many people.

## Closing Remarks

Once again, I am forever grateful to work alongside Dream Toaster on another Risk of Rain project. I feel I had a lot more of an essential role on this one compared to Alloyed Collective, it was definitely intimidating to be given a big feature like the trials. It was a lot of hard work from everyone on the team and I hope I am able to work with them again!