# Design Choices
At first, we used A * to search the offensive and defensive path, while used approximate Q learning to choose the offensive strategy. As the competitions continues, we found that the learning algorithm could lead to some terrible results that we do not expect to happen. For example, our Pacman sometimes choose to get the farthest distance from the enemy by crashing into the enemy. Therefore, we decide not to mix the learning algorithm with A* in the final competition to prevent the occurrence of unknown disadvantages.

# Offensive Agent
In the beginning, we use A* to search the path to the middle line, the target of our offensive agents are the top and bottom of the middle line separately.

![AiTodiffborder](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/AiTodiffborder.gif)

When the Pacman achieve to the midline, the next action depends on the position of the enemy's ghost. If the Pacman does not detect an enemy's ghost, then it will pass the midline directly. If there is an enemy's ghost nearby (in 5 squares), the Pacman will choose another port to enter the blue area to avoid the ghost. In this case, the Pacman will select the closest port using A* unless it does not detect an enemy's ghost.<br>

After entering the blue area, the Pacman will eat the closest food and try its best to avoid ghost. When the Pacman already eat enough foods, it will calculate the closest path back to the red area and go back. If there is an enemy's ghost near the Pacman and the distance is less than three (manhattan distance), the Pacman would judge its following action by how much food it carries: the Pacman carrying with six food or more will go home, otherwise, it goes to find a nearby capsule. Things would be different if there are no more capsules: the Pacman that carrying with food will go home directly when it detecting a nearby enemy's ghost. Otherwise, it just looks for food and tries its best to avoid the ghost.<br>

When a Pacman collides with the enemy's ghost, the Pacman will reborn in its starting position without any added score. In particular, there are randomly distributed capsules in each area of the map. Once a Pacman eats a capsule, the ghosts in the opponent's team will be "scared" for the next 40 steps, or until they are eaten and reborn. When a Pacman collides with a "scared" ghost, the Pacman will be unaffected while the ghost will reborn in its starting position and end its "scared" state. <br>


# Defensive Agent
The ghost could get the position of red food that need to be defended at the beginning of the competition. First of all, our ghost moves towards the midline but the ghost does not need to enter into the blue area.  When the enemy's Pacman eats our red food, we can infer the location of their Pacman from the position of the latest red food that has been eaten. Then our ghost will move towards it. Now we could get a new list of our remaining food and potential position of enemy's Pacman. <br>

As soon as our ghost detecting an enemy's Pacman nearby, the ghost will calculate the closest distance to this Pacman and move towards it. If an enemy's Pacman eats our red food, the information of food will be updated and the positions of the disappeared food become the target position of our ghost. If a Pacman collides with ghost, this Pacman will spit out food and food information about the whole map will be updated.<br>

In particular, a ghost in a scared state will avoid meeting the enemy's Pacman, while the agent will recalculate the distance from the current position to the enemy's Pacman.<br>

Both of our agents implement defensive strategy after 1100 moves if they in the red area at that time.<br>

![AiToturedef](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/AiToturedef.gif)






[Next Page ](https://github.com/NasTul/AIPlanningforAutonomy/wiki/approximate-Q-learning)
