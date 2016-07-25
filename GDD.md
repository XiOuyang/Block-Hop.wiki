## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
Build a creative path to be able to move your simple block to a designated spot on the map in order to clear a level. Test your ingenuity, go up as far as you can up the levels!

#### Gameplay Mechanics
Player has a toolbox on the screen containing circles, squares, and triangles in limited amounts. Must use these tools to construct a path to the designated point. In game objects will obstruct you from the goal; you must avoid them.

#### Level Design
A typical level may include sections for traps, or high areas that cannot be traversed through normal movement and jumping. As player goes up in levels, there will be more traps that are difficult to avoid, and high areas that requires more thought to get there.

[Back to top ^](#)

---

### Technical

#### Scenes
For the minimal viable product, each level will be it's own gameplay scene. On the left hand side of the scene will be a space to hold the objects used to build the path. The Player block will start at the bottom of the screen. If you fail to reach the designated point or you hit an fatal obstacle, the restart button will appear and be able to use. After MVP there will be a title scene containing a start button and a restart button centered on the screen, with a title on top of that in bold.

#### Controls/Input
'building blocks' will be in a space on left side of screen. Player will tap and drag them to a desired position on the scene. There will also be 3 buttons on the bottom right corner of the screen, for moving left, right, and jumping. To move left player will tap and hold the left/right button, and to jump player will tap the jump button.


#### Classes/SKS
gameScene class & gamescene.sks file - to generate and control the gameplay of the game scene
tools class - To generate building blocks necessary for the game
player class - to generate and control the player block
mainMenu class & mainmenu.sks file - to generate & control main menu
levels.sks file - to generate each individual level of the game

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_
* Finish game set up: sketch out a few levels of game, make sprites, get all background art for first few levels, make block move

#### Week 2
_finishing a playable build_

day 1:  particle effect under objects, collision with goal no reset, lyft bug(states -> refer to robot wars)
day 2: particle effect, lyft
day 3: fixed lfyt, fixed collision issue. To Do: Fix contact issue, add particle effects/lighting/animations
day 4: fixed contact issues, added shadows using light source and collision
day 5: add particle effect/animation
TO DO: SKShader, atan2
* [goals for the week, should be finishing a playable game]

#### Week 3
* [goals for the week]
day 1: SKShader, atan2, animations

#### Week 4
* [goals for the week, should be finishing all core gameplay]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]