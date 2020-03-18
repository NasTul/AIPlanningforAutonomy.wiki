# Youtube presentation

https://youtu.be/kLZm4CvVuqA
<br>

# UoM COMP90054 Contest Project




- [1. Home and Introduction](https://github.com/NasTul/AIPlanningforAutonomy/wiki)
- [2. Design Choices (Offense/Defense)](https://github.com/NasTul/AIPlanningforAutonomy/wiki/design_choices)
    - [2.1 Approach approximate Q-learning](https://github.com/NasTul/AIPlanningforAutonomy/wiki/approximate Q-learning)
    - [2.2 Approach A*](https://github.com/NasTul/AIPlanningforAutonomy/wiki/A-star)
- [3. Approach Evolution and Experiments](https://github.com/NasTul/AIPlanningforAutonomy/wiki/experiments)
- [4. Conclusions and Improvements](https://github.com/NasTul/AIPlanningforAutonomy/wiki/conclusion and future improvements)

[Next Page ](https://github.com/NasTul/AIPlanningforAutonomy/wiki/design_choices)

# Introduction
The aim of this project is to design Pacman Agents for the competitions to capture as much food as possible and get high scores. The agents should be able to control offensive Pacman and defensive ghosts in a random map. The map is divided into a red area and a blue area, while the size of the red area is equal to the blue one. The agents are designed to eat as much blue food as possible on the blue area (enemy area) and prevent the enemy's Pacman from eating red food on the red area (our area). The team would not get more score until their Pacman returns to their own area with food. In particular, there are randomly distributed capsules in each area of the map. Once a Pacman eats a capsule, the ghosts in the opponent's team will be "scared" for the next 40 steps, or until they are eaten and reborn. When a Pacman collides with a "scared" ghost, the Pacman will be unaffected while the ghost will reborn in its starting position and end its "scared" state. The condition for winning is that the team eats all the food in the enemy area within the specified time or get higher scores at the end of the specified time.

In order to win the competition, it is necessary to use some appropriate artificial intelligence techniques to design our agents. Therefore, we will describe the techniques we use and the detail of our experiments in the following sections.

<b> Assumptions:  </b>
*  Agents can only observe enemies' location only if they are in five Manhattan distance. In addition, the agent could always get the maze distance from the map. Thus, the location of unobserved opponents can be approximately calculated by the hypothesis of agent algorithm. One the one hand, if a Pacman detects an enemy's ghost, the Pacman will find a way to avoid being eaten. On the other hand, if a ghost detects an opposing Pacman, it will try to capture this Pacman.<br>
*  Each agent can be a role of Pacman or ghost, which depends on the area they're in.<br>
*  If a Pacman is eaten by an enemy's ghost, the Pacman will reborn in its starting position as a ghost and lose all the food it carries. This food will reappear near where Pacman died.<br>
*  If the time for searching a path using A*  more than 0.7 seconds, the agents will stop searching.<br>


## Team Members
![](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/_20190914153205.png)

Team Name: PacManGo

Team Members:<br>
Name: Jingsong Hou<br>
Student Number:1079312 

Name: jiayang Ao<br>
Student Number:1046679

Name: Lin Li<br>
Student Number:964046




[Next Page ](https://github.com/NasTul/AIPlanningforAutonomy/wiki/design_choices)
