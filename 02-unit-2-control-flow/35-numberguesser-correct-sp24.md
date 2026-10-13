```
import random
secret_number = random.randint(1,100)
low = 1
high = 100
#print(secret_number)

user_guess = low-1
number_of_guesses = 0
while(user_guess!=secret_number):
  user_guess = int(input(f"Pick a number between {low} and {high}:  "))
  number_of_guesses+=1
  if (user_guess>high or user_guess<low):
    print("Guess out of bounds.")
  elif(user_guess>secret_number):
    print("You guessed too high")
    high = user_guess-1
  elif(user_guess<secret_number):
    print("You guessed too low")
    low = user_guess+1
  else:
    print("That's correct")

# To get out of this loop, they guessed correctly
print("You win")
print(f"It took {number_of_guesses} guesses!")
```