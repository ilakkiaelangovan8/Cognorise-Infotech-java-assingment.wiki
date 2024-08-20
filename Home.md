Welcome to the Cognorise-Infotech-java-assingment wiki!

Here I done my CognoRise Infotech assignment 

1) **calculator - Explanation:**
> * User Input:
> * Uses Scanner to read two numbers and an operator from the user.
> * Arithmetic Operations:
> * Performs addition, subtraction, multiplication, or division based on the operator provided.
> * Exception Handling:
> * Handles division by zero using ArithmeticException.
> * Handles invalid operators using IllegalArgumentException.
> * Catches any other exceptions with a generic Exception handler.
> * Resource Management:
> * Closes the Scanner in the finally block to ensure resources are properly released.

2) **Hangman Game - Explanation:**
> Word Selection:

> A list of words is used to randomly select one for the game.
> Game Initialization:

> The guessedWord array is initialized with underscores to represent unguessed letters.
> A list of wrong guesses is maintained to track incorrect guesses.
> Game Loop:

> Prompts the user to guess a letter.
> Updates the guessedWord if the letter is correct or adds it to wrongGuesses if incorrect.
> Displays the hangman figure based on the number of incorrect guesses.
> Hangman Figure:

> Uses a switch statement to display different stages of the hangman figure based on the number of incorrect guesses.
> Game Over:

> The game ends when the user guesses the word or runs out of attempts, displaying the appropriate message.

3) **Number Guessing Game - Explanation:**

* Random Number Generation: A random number between 1 and 100 is generated using Random.nextInt(100) + 1.
* User Input: The program uses Scanner to get the user's guess.
* Feedback: It provides feedback based on whether the guess is too high, too low, or correct.
* Loop and Attempts: The game allows up to 5 attempts (modifiable) and uses a while loop to track attempts and game state.
* End of Game: If the user doesn't guess the number within the allowed attempts, the correct number is revealed.
