Welcome to the pygame wiki!
Ping Pong Game with Rock-Paper-Scissors

Overview:

This is a Ping Pong game with an integrated Rock-Paper-Scissors feature. Players compete in a traditional Pong match, but before each game starts, they play Rock-Paper-Scissors to determine which side of the screen they will start from.

Features:

1)Ping Pong Gameplay - Play a classic Ping Pong game where two players control paddles to hit the ball back and forth.

2)Rock-Paper-Scissors - Before each match, players play Rock-Paper-Scissors to determine which player serves first.

3)Dynamic Background - The game features a gradient background that changes color.

4)Music - Background music plays during the game.

5)Scorekeeping - The game keeps track of scores for each player.

6)Game Over Screen - Displays a message indicating which player won and provides options to quit or play again.

Controls:

1)Player 1 (Left Paddle) - 

Move Up: W key

Move Down: S key

2)Rock-Paper-Scissors Choices(Left Player) -

Rock: 1

Paper: 2

Scissors: 3

3)Player 2 (Right Paddle) -

Move Up: Up Arrow key

Move Down: Down Arrow key

2)Rock-Paper-Scissors Choices(Right Player)

Rock: J key

Paper: K key

Scissors: L key

Game Mechanics

1)Rock-Paper-Scissors:

-Players choose Rock, Paper, or Scissors to determine who serves first.

-If there is a tie, players must choose again until there is a winner.

2)Ping Pong Match:

-Players control paddles to keep the ball in play.

-The game ends when one player reaches the winning score (11 points).

-The player who wins the Rock-Paper-Scissors round serves first.

3)Score Tracking:

-The score is displayed at the top of the screen.

-The game resets the ball position when a point is scored.

-The game ends when either player reaches the winning score.

4)Game Over:

-The game displays a "Game Over" screen with the winner.

-Options to quit the game or play again are provided.

Code Structure:

1)Initialization:

-Sets up the game window, initializes pygame, and loads resources.

2)Game Loop:

-Handles game events, updates game state, and draws the game screen.
3)Functions:

reset_ball(): Resets the ball position and direction.

draw_gradient_background(): Draws a gradient background.

draw_game(): Draws game elements including paddles, ball, and score.

draw_buttons(): Draws buttons on the game over screen.

rock_paper_scissors(): Handles the Rock-Paper-Scissors game.

game_over_screen(): Displays the game over screen.

Requirements

-Python 3.12.4

-Pygame library

-Background music file (Background.mp3) in the Music directory
How to Run:

1)Ensure Python and Pygame are installed.

2)Place the background music file in the Music directory.

3)Run the script:pingpong.py
