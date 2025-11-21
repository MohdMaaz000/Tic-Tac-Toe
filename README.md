Tic Tac Toe

A minimal implementation of the Tic Tac Toe game built using HTML, CSS, and JavaScript. The project provides a clean UI, responsive layout, and basic game logic for two players on the same device.

Features

Classic 3x3 Tic Tac Toe board

Two-player local gameplay

Win detection for rows, columns, and diagonals

Draw detection

Reset functionality

Lightweight structure using only HTML, CSS, and JavaScript

Project Structure
/
├── index.html
├── style.css
└── script.js

How to Run

Clone the repository

git clone https://github.com/MohdMaaz000/Tic-Tac-Toe.git


Open index.html in any browser.

How It Works

Each cell listens for click events.

Game state is stored in a 3x3 array.

After every move, the script checks for three conditions:

Any row match

Any column match

Any diagonal match

If no empty cells remain and no winner is found, the game ends in a draw.

Future Improvements

Add scoreboard

Add AI opponent

Improve styling

Add animations

License

This project is open-source and free to use.
