# my-first-year-project-



i forgot to post it 😭

Project: Maze Solver Game

 

Description: Create a game where a player needs to navigate a maze to reach the exit. The player will solve the problem by moving through the maze step by step, avoiding dead ends, and finding the shortest path to the goal. This game demonstrates problem-solving skills as it involves logic to navigate through the maze and find a solution.

 

 

 

Why It’s a Good Fit:

 

1. Problem-Solving Focus:
 

The maze itself is the problem, and finding the exit is the solution.

 

Players need to use logical thinking to navigate the maze.

 

 

 

2. Programming Concepts:
 

Arrays (to represent the maze grid).

 

Loops (for player movement).

 

Conditionals (to check valid moves and winning conditions).

 

Functions (to modularize code for checking moves, displaying the maze, etc.).

 

 

 

3. Not Too Complex:
 

The project is simple enough for a beginner but can be made impressive with additional features like a scoring system or time-based challenges.

 

 

 

 

 

 

Game Mechanics:

 

1. The maze is represented by a 2D array (e.g., 5x5 or 10x10).
 

0 for open paths.

 

1 for walls.

 

E for the exit.

 

S for the starting position.

 

 

 

2. The player uses keyboard input (W, A, S, D) to move up, left, down, or right.
 

 

3. The game ends when the player reaches the exit.
 

 

 

 

 

Development Steps:

 

1. Initialize the Maze:
 

Use a predefined 2D array to create a simple maze layout.

 

Int maze[5][5] = {

   {1, 1, 1, 1, 1},

   {1, 0, 0, 0, 1},

   {1, 0, 1, 0, 1},

   {1, 0, 1, 0, 1},

   {1, 1, 1, 0, 1}

};

 

Define the starting point (S) and exit (E).

 

 

 

2. Display the Maze:
 

Print the maze in a user-friendly way, showing the player’s current position.

 

 

 

3. Player Movement:
 

Take user input (W, A, S, D) to move the player.

 

Check if the move is valid (i.e., not into a wall or out of bounds).

 

Update the player’s position and redraw the maze.

 

 

 

4. Winning Condition:
 

Check if the player’s position matches the exit’s position.

 

Display a congratulatory message upon winning.

 

 

 

5. Error Handling:
 

Ensure invalid inputs don’t crash the program.

 

Handle cases where the player tries to move into a wall.

 

 

 

 

 

 

Optional Enhancements:

 

1. Scoring System:
 

Add a score based on the number of moves. Fewer moves = higher score.

 

 

 

2. Dynamic Mazes:
 

Randomly generate mazes for each game.

 

 

 

3. Time Challenge:
 

Introduce a timer to add difficulty.

 

 

 

4. Hints:
 

Allow the player to use a limited number of hints to reveal the next step.

 

 

 

 

 

 

Sample Output:

 

Maze:

1 1 1 1 1

1 S 0 0 1

1 0 1 0 1

1 0 1 0 1

1 1 1 E 1

 

Enter your move (W/A/S/D): D

 

After moving right:

 

Maze:

1 1 1 1 1

1 0 S 0 1

1 0 1 0 1

1 0 1 0 1

1 1 1 E 1

 

Enter your move (W/A/S/D): S

 

 

 

Why It’s Impressive:

 

The game inherently demonstrates problem-solving as the player must navigate the maze logically.

 

The project has clear potential for enhancements, showing creativity.

 

It’s easy to explain and visually engaging for a demonstration.

 

 

This project aligns perfectly with an engineering student’s assignment to showcase problem-solving skills without being overly complex.

 

 

 
