```
import random
low = 1
high = 100
secret_number = random.randint(1,100)
# print("Ssh, don't tell anyone, the secret number is {}".format(secret_number))

user_guess = int(input("Guess a number between {} and {}\n".format(low, high)))
guesses = 1
while(user_guess != secret_number):
    if (user_guess<low or user_guess>high):
        user_guess=int(input("Guess out of bounds, try again:\n"))
        guesses+=1
        continue
    if (user_guess<secret_number):
        print("Too Low!")
        low = user_guess+1
    else:
        print("Too High")
        high = user_guess-1
    print("Guess again")
    user_guess = int(input("Guess a number between {} and {}\n".format(low, high)))
    guesses+=1
print("Good Job!")
print("That took {} guesses".format(guesses))

```