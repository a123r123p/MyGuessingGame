🎯 Guesser Game (Java Console Application)
📌 Overview

The Guesser Game is a simple Java console-based game where:

One Guesser selects a number.
Three Players try to guess that number.
The Umpire collects all inputs and decides the winner(s).

🚀 How the Game Works
The game starts.
The Guesser inputs a number.
Three players (Player 1, Player 2, Player 3) enter their guesses.
The Umpire compares all guesses with the Guesser’s number.
Results are displayed:
One winner
Multiple winners
All winners
Or no winners

🏗️ Project Structure
---------------------------------
GuesserGame/
│
├── Guesser.java      // Handles guesser input
├── Player.java       // Handles player input
├── Umpire.java       // Game logic & comparison
└── MyGuesserGame.java // Main class (entry point)

🧠 Classes Description
-----------------------------------
🔹 Guesser
Takes input from the guesser.
Stores the number to be guessed.

🔹 Player
Takes input from each player.
Each player guesses independently.

🔹 Umpire
Collects numbers from guesser and players.
Compares guesses.
Declares winner(s).

🔹 MyGuesserGame
Main class.
Starts and ends the game.

▶️ How to Run
------------------------------------
Step 1: Compile
javac GuesserGame/*.java

Step 2: Run
java GuesserGame.MyGuesserGame

💡 Sample Output
----Start The Game----
Guesser Guess your number
5
Player1 guess your number
5
Player2 guess your number
3
Player3 guess your number
5

player1 and player3 won the game
-----GAME OVER-----

⚠️ Notes / Improvements
-------------------------------------------

Avoid creating multiple Scanner objects (can cause memory issues).

You can improve the game by:
Adding input validation
Limiting number range (e.g., 1–100)

Adding replay option
Using loops instead of repeated code
🔧 Suggested Improvement (Important)
--------------------------------------------

Instead of creating multiple Scanner objects:
Scanner scan = new Scanner(System.in);
Use a single shared Scanner across classes.

📚 Technologies Used
Java (Core Java)
OOP Concepts (Encapsulation, Class Interaction)

👨‍💻 Author
Arpan Mondal
