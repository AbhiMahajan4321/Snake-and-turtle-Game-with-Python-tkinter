# Snake-Game-with-Python-Tkinter
A classic Snake game built with Python and Tkinter. The player controls the snake with arrow keys to eat food, grow longer, and score points while avoiding collisions with walls or itself. Features a live score display, smooth movement, random food placement, and a clean GUI.

This project is a GUI-based Snake Game developed using Python’s Tkinter library. The game revives the nostalgic snake arcade gameplay where the snake continuously moves, and the player must guide it to eat food items while avoiding collisions. Every time the snake eats, it grows in length, making it more challenging to survive.

# Features:
  - Interactive Gameplay – Control the snake with arrow keys
  - Snake Growth – Snake grows longer each time food is eaten
  - Random Food Placement – Food spawns at random positions on the grid
  - Score Tracking – Score updates instantly on the screen
  - Collision Detection – Game ends when hitting walls or the snake’s own body
  - Clean GUI – Simple canvas layout with live score display
  - Game Over Screen – Displays a centered “GAME OVER” message when the game ends
  - Smooth Animation – Snake moves continuously with timed updates
  - Auto-Centered Window – Game window opens centered on the user’s screen

# Working:
  - The game initializes with a snake (made of squares) and a food item (a red circle).
  - The snake moves in the chosen direction using arrow key controls.
  - Each move:
    - If the snake’s head touches food → The score increases, snake grows, and new food spawns.
    - If no food is eaten → The tail square is removed, simulating movement.
  - Collision checks are performed every turn:
    - If the snake hits the walls or itself, the game ends.
  - Tkinter’s after() method creates a game loop, ensuring smooth continuous updates.
  - The score is displayed at the top, and when the game ends, a GAME OVER text is shown.

# Screenshots:

<img width="715" height="470" alt="Screenshot 2025-09-23 191216" src="https://github.com/user-attachments/assets/dcb3777f-040e-4003-b7f0-2a96fb83fba0" />

<img width="718" height="493" alt="Screenshot 2025-09-23 191235" src="https://github.com/user-attachments/assets/1860432b-0045-4488-ae7f-17b1f4ca6533" />
