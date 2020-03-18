## A* Search ##


A* is a search algorithm. It starts from a specific starting node of a graph and aims to find a path to the given goal node having the smallest cost. At each iteration of its main loop, A* needs to determine which of its paths to extend, based on the cost of the path and an estimate of the cost required to extend the path all the way to the goal. We can use a formula to express this:f(n)=g(n)+h(n).In this formula, n is the next node on the path, g(n) is the cost of the path from the start node to n, and h(n) is a heuristic function that estimates the cost of the cheapest path from n to the goal.
In the code, firstly we create a Priority queue, takes out the higher priority position. Then we create two empty arrays. The one is designed to contain nodes that have been visited. The other is designed to contain paths from the initial position to the current node. At the beginning, we put the initial state into the queue and the priority is 0. Since the queue is not empty, we can take the state stored in the queue and start accessing the node. In this case, we are able to get the coordinates of the current node and the path from the initial position to the current node. When the target node is found, the system will return the path. Add the node to the visited array and get all successor nodes of the access node if the current state is not accessed.
To calculate the value of f(n), we need to know the value of g(n) and h(n). In this formula, g(n) is the cost of the path that have been moved and h(n) is a heuristic function that estimates the cost of reaching the target node. If the successor node is not visited, the system will put its state and actions on the queue.
In our strategy, the A* search algorithm is used to find the path to the boundary. When we meet the opponent in the boundary, we also use A* to find another way to the other area.

![](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/879493be19abde65b1e0637ae296e91.png)

And the maze distance of the game itself does not take into account whether there are ghosts inside. We use the A* search algorithm instead of the maze distance to calculate the distance to the target. If an enemy's ghost exists in the expected path (as the figure below), the distance of this path will be recalculated by plus a larger value.

![](https://raw.githubusercontent.com/NasTul/MarkdownPhotos/master/b92e791b90674d2a229799bb92384d1.png)

[Next Page ](https://github.com/NasTul/AIPlanningforAutonomy/wiki/experiments)