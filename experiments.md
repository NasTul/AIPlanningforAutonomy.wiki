
# Evolution of the Approach
<b>route optimization</b>:<br>
At the beginning of the game, our agents move to the nearest boundary. However, the initial coordinates of the two agents were so close that we moved to the same location and the enemy could use an agent to block our two agents.

![onenemy](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/onenemy.gif)
Figure 1
![twoenmey](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/twoenmey.gif)
Figure 2


Then we changed the strategy, the two agents chose different boundary ports to move at the beginning of the game.

![AiTodiff](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/AiTodiff.gif)
Figure 3

In some special maps, we find some paths are very deep with only one entrance. If our Pacman does not detect ghosts nearby and moves along these paths, it is more likely to collide with the ghost. Here, We define these paths as dangerous corners. 

![AiTocorner](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/AiTocorner.gif)
Figure 4

The first thing we need to do is to find the coordinates of the dangerous corners. After getting the coordinates of corners with three walls, we also regard these corners as walls. And then we repeat these actions again and again until we could only find the corners without three walls. In this case, we can get all coordinates of the dangerous corners and their entrances. If a Pacman detects ghost which is not in a scared state, the Pacman will leave away from dangerous corners. If the Pacman was already in the dangerous corner when it detecting a ghost, it calculates the distance d1 from the current position to the entrance and distance d2 from ghost position to the entrance. If d1 is equal or smaller than d2, Pacman will return and leave the dangerous corner. If d1 is larger than d2, Pacman will move deeper to find a capsule. When Pacman finds a capsule, it would no afraid of the ghost anymore. However, if there are no more capsules in the dangerous corner, the Pacman will stop. There are 15 seconds of preparation time before the start of the game, and we used that time to calculate the coordinates of all the dangerous corners on the map and to avoid those dangerous corners as much as possible when the Pacman ran away. A dangerous corner is similar to the pink in the following figure.

![AiTocorneravoid](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/AiTocorneravoid.gif)
Figure 5

In the experiment, we also found that the maze distance of the game does not rule out the existence of the ghost inside. This may lead to a mistake to calculate the nearest food distance because we need to bypass the enemy's ghosts to eat food. So we designed our own maze distance. We used A * to search for the path of nearby food and return the path length as the distance. If there are enemy's ghosts in the path, we added a larger value to the path length.

<b>strategy optimization</b>:<br>
At the beginning of the game, we used an agent to attack and an agent stay in a defensive state, but as the game went on, we found that when the opponent eat the capsules, the defence will be ineffective.

Competition results: Position - 48/53 | Percentile - 90%
![473c5cf79b96bdecda26aff62e7a09f](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/473c5cf79b96bdecda26aff62e7a09f.png)

Then we improved the strategy by adding a function to change the state. At the beginning of the game, the initialization of the agents status are defensive and offensive respectively, as the game goes on, when the opponent eats the capsule, all of our agents turn to attack. In other cases, our ghost which is closer to the enemy's Pacman turn to defence, while the other one turn to attack.

Competition results: Position - 25/45 | Percentile - 55%
![db500cd0ad6bef696841d3d7757f8e1](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/db500cd0ad6bef696841d3d7757f8e1.png)

Although there was an improvement, the score was still not high. At last, we decided to start with two offensive Agents. If our agent stays in the red area at the last 500 moves, we thought it was too late to offensive so it becomes a defensive one. Another situation is that there are less than 3 food in the blue area: except the food carrier, the agent will no longer continue to attack and turn to a defensive status. According to the observation, the competition results are greatly improved.

Competition results: Position - 12/45 | Percentile - 26%
![43c99128114ac1ae4e3d2321054e5bb](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/43c99128114ac1ae4e3d2321054e5bb.png)

We calculate the score of different paths by multiplying the weight by the features, and our agents choose the one with the highest score as their strategy. One of the features, food distance, is the distance from Pacman to its closest food.

In some cases, Pacman will not eat food but stop beside. This is because once the Pacman eat this food,  the food distance will increase since it only considers the existing food as the closest food. Thus, the score of this path may get worse. To solve this problem, we increase the weight of the food score and decrease the weight of food distance.

At first we did not realize that our agents could share their horizons with teammate, that is to say, once an agent find an enemy, the other one feels the same way, so the following problems would arise. 
![AiToshareerror](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/AiToshareerror.gif)

To solve this problem, we added the distance of the nearest ghost in calculation to determine whether the agent need to avoid the enemy.


<b>Approximate Q Learning</b>:<br>
We implemented Approximate Q Learning in file approximateQAgent.py and using 
`python3 capture.py -r approximateQAgent.py  -b  enemy  -x 10 -n 9 -l RANDOM10` <br>
to train our agent. like follow figure.
![_20191016195220](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/_20191016195220.png)

We used Approximate Q Learning to fine-tune the weights at each step of the Agent execution. We found that incorrect rewards or initial weights would make the trained agent more and more stupid. Like follow figure, Our agents will follow the enemy's ghosts
![followenmy](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/followenmy.gif)
[Next Page ](https://github.com/NasTul/AIPlanningforAutonomy/wiki/conclusion and future improvements)