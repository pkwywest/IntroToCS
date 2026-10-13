```python.run
import random

low = 1
high = 100
secret_number = random.randint(low, high)
#Set the answer to be wrong initially
guess = -432

#Set up a counter to track their guesses
counter = 0
#Check to see if guess == secret_number
#If not, continue through the loop
while guess != secret_number:
  #This runs until guess==secret_number
    
  guess = int(input("Guess a number from {} to {}: ".format(low,high)))
  counter += 1
  if guess > secret_number:
    high = guess
    print("Too High!")
  if guess < secret_number:
    low = guess
    print("Too Low!")
print("Great job, you guessed {}! ".format(secret_number))
print("Game over. A winner is you!")
print("It took you {} guesses".format(counter))






```