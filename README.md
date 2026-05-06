import random

def play_game():
    print("--- Welcome to the Number Guessing Game! ---")
    print("I'm thinking of a number between 1 and 100.")
    
    # Generate the secret number
    secret_number = random.randint(1, 100)
    attempts = 0
    guessed_correctly = False

    while not guessed_correctly:
        try:
            # Get user input
            user_guess = int(input("\nEnter your guess: "))
            attempts += 1

            # Logic check
            if user_guess < secret_number:
                print("Too low! Try a higher number.")
            elif user_guess > secret_number:
                print("Too high! Try a lower number.")
            else:
                print(f"🎉 Correct! You found it in {attempts} attempts.")
                guessed_correctly = True
        
        except ValueError:
            print("Invalid input! Please enter a whole number.")

if __name__ == "__main__":
    play_game()
# Rohit_number-guessing-game
