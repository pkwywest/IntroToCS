```
import random
secret_number = random.randint(1,100)
low = 1
high = 100
#print(secret_number)

user_guess = int(input(f"Pick a number between {low} and {high}:  "))
number_of_guesses = 1
while(user_guess!=secret_number):
  if(user_guess>secret_number):
    print("You guessed too high")
    high = user_guess-1
  else:
    print("You guessed too low")
    low = user_guess+1
  user_guess = int(input(f"Pick a number between {low} and {high}:  "))
  number_of_guesses+=1
# To get out of this loop, they guessed correctly
print("You win")
print(f"It took {number_of_guesses} guesses!")
```