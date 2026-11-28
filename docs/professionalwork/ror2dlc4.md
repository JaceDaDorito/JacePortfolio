---
sidebar_position: 1
---

# Risk of Rain 2: Hallowed Concepts

|Studio|Role|Engine|Dates|
|----|----|----|----|
| Dream Toaster LLC |Level Designer & Technical Artist| Unity 3D | 2026 |

## Project Summary
Hallowed Concepts is Risk of Rain 2's fourth expansion exploring N'kuhana's influence on the planet. The expansion focuses on introducing new risk-reward systems such as the Hexes, Trials, and N'tormat.

### [Trailer Link](https://www.youtube.com/watch?v=uttXlVJrgEg)
[![Trailer Link](/img/Hallowed_Concepts_Steam_Banner.png)](https://www.youtube.com/watch?v=uttXlVJrgEg)

## Responsibilities
- Design, implement, and balance a majority of the new Trials.
- Create new systems to pair with the new Trials (Pickup Cleaner Wave, Player Teleport Overrides, Monster Pool Overrides, Player Level Syncing, etc.)
- Create new Levels for the Trials of N'kuhana (Trial of the Conduit & the Trial Completion Tower).
- Create a large portion of visual effects for each of the trials.
- Create UX elements for the trials' objectives & "Reckoning" timer.
- Create the visual setpieces & skybox for the Echo of Providence fight.
- Create a quick prototype level for the Echo of Providence fight.  
- Storyboard an initial draft of the Echo of Providence cutscene.
- Implement and balance new DLC4 monsters into existing stages.
- Make monster pools for the new DLC4 maps.
- Bug fixes for new levels and trials.

## My Role As A Developer

After the heels of Alloyed Collective, I was once again contracted by Dream Toaster to work on level design related tasks for the next expansion. Unlike DLC3, I wasn't  relegated to being a developer mainly in charge of various aspects of the expansion's progression. I was tasked with designing a flagship feature of Hallowed Concepts: the Trials of N'kuhana.

### Trials

There are nine trials total that fit into one of three categories: Predation, Mortality, and Survival. I designed and programmed more than half of the trials with them being:

- Trial of the Scavenger's Dream
- Trial of Infernal Greed
- Trial of the Conduit
- Trial of the Lesser Echoes
- Trial of the Abyss

I was also responsible for balance changes, visual elements, and bug fixes for all the trials- including the ones I didn't design directly. For Trial of the Conduit specifically, I also was tasked for putting together the initial level blockout of the race.

|![Conduit Trial](/img/TrialLevel_Conduit.gif)|
|-|

The trials are in a unique position in the game because it raises a lot of questions on how it would interface with the already existing systems in the game:

- How does the game convey which trial is in effect?
- If players have their main power scaling revoked (items being removed), how would the trials handle player and monster level?
- What does the trial need to prepare for the playing space before players enter the level?
- How does the trial clean up the playing space after the trial is over?
- If players are being teleported to a new zone after trial completion, how does the game allow players to have a last moment chance to grab items? (All items collected in the trial is added to the pool of rewards players can choose at the end of the trial.)
- If players have a revive (Dio's Best Friend and Seeker Revive), how does the game handle player death after trial failure?
- How does the game convey the amount of time left before the trial ends?

These were all questions I had while making the trials and I was able to create various systems in response.

For conveyance, I made a pop-up that would take effect shortly after players loaded into the level. It contained the trial's unique name and objective. This tech was pre-existing within the game's item and Artifact Reliquary pop-ups, I just made new visuals for flavor. I also created HUD elements for some of the trials' objectives.

|![Trial Popup](/img/Trial_Objective.gif)|![Trial Objective Bar](/img/Trial_Objective_Bar.gif) |
|-|-|

To address monster and player balancing, I designed a system that would temporarily override xp levels with fixed values whilst in a trial. These are all controlled by bespoke Unity components in each trial scene. Player and monster levels will resume to their normal state and scaling when players exit the trial.

|![Trial LVL](/img/Trial_LVL.gif)|
|-|

Since each class of trial shares the same Unity scene, each trial needs its own setup routine. I was in charge of creating and bug fixing these setup routines which included picking the spread of temporary items, selecting director pools for monsters and interactables, toggling scene elements, and controlling the navigation node graph state. The example below shows the same map, Winnowing of Survival, with two different trials.

|![Trial Abyss](/img/Trial_Abyss_Setup.png)|![Trial Casaulity](/img/Trial_Causality_Setup.png) |
|-|-|

The same applies Winnowing of Mortality. Despite there being a unique obstacle course for each trial, the setup routine disables the courses not in effect and spawns players on the correct track. 

The trial clean up routine is a lot more straight forward and universal compared to the setup routines. The main highlight of the trials' end sequences is the green pulse wave that radiates from the big crystal in the sky or from the goal of the Mortality trials. I created the pulse wave as a dual purpose mechanism that destroys leftover items and transports players. It serves as both a visual queue for the completion of a trial and an indication for when players will be teleported (or killed if the trial was failed).

|![Trial End Sequence](/img/Trial_EndSequence.gif)|
|-|

I was also responsible for designing and polishing the Trial Completion Tower. I made the skybox, visual effects, portals, level blockout, and general composition of the area. I did not make the stained glass window textures that is also present on a lot of promotional art

|![Trial Completion Tower](/img/TrialLevel_End_Area.gif)|
|-|