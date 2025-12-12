import random

def hangman():
    # List of words for the game
    words = ["python", "computer", "science", "hangman", "project", "programming"]
    
    # Select a random word
    word = random.choice(words)
    guessed_word = ["_"] * len(word)
    attempts = 6
    guessed_letters = []

    print("===== HANGMAN GAME =====")

    # Main game loop
    while attempts > 0:
        print("\nWord: ", " ".join(guessed_word))
        print("Attempts left:", attempts)
        print("Guessed letters:", guessed_letters)

        guess = input("Enter a letter: ").lower()

        # invalid input
        if len(guess) != 1 or not guess.isalpha():
            print("Invalid input. Please enter a single letter.")
            continue
        
        # repeated guess
        if guess in guessed_letters:
            print("You already guessed this letter.")
            continue
        
        guessed_letters.append(guess)

        # correct guess
        if guess in word:
            print("Correct guess!")
            for i in range(len(word)):
                if word[i] == guess:
                    guessed_word[i] = guess
        else:
            print("Wrong guess!")
            attempts -= 1

        # check win condition
        if "_" not in guessed_word:
            print("\n🎉 CONGRATULATIONS! You guessed the word:", word)
            break

    # lose condition
    if attempts == 0:
        print("\n❌ GAME OVER! You ran out of attempts.")
        print("The correct word was:", word)

# Run the game
hangman()
