Pixel Game

This is my project for the SkillMe internship: a small game that runs in the terminal, written in C++. I'm building it week by week.

How to play

You are the @ symbol at the bottom-left of a 10x10 grid. Reach the G in the top-right corner to win. Press w to move up, a for left, s for down and d for right, then press Enter. Press q to quit.

Rules

You can't walk off the grid. If you try, nothing happens and it doesn't count as a move. There are 5 to 8 obstacles (#) placed randomly every time you start. They never land on you, on the goal, or on each other. You start with 3 lives. If you walk into an obstacle, you lose a life and the move is blocked, so you stay where you are. Lose all 3 lives and the game is over. The game counts your moves and shows the total when you win.

How the code works

The Player class holds the position and handles movement, and it stops at the edges. The Obstacle struct stores each obstacle's position and symbol. A vector keeps the list of obstacles, and one draw function shows the player, obstacles and goal together.

How to run it

Compile it with this command: g++ -std=c++17 week2.cpp -o week2.exe

Then open week2.exe. On Mac or Linux, change cls to clear in the code.

Things that don't work yet

Capital letters are ignored, so you need lowercase w, a, s and d. Clearing the screen and pausing at the end only work on Windows.

A bug I'm happy I fixed

My first .exe crashed on other computers with a missing DLL error. Compiling with -static solved it.
