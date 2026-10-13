Let's create a number guessing game.

The goal is to have Python generate a random number for us.

Eventually we'll write the program so that we pick starting numbers, but for now, we'll have it generate a random number between 1 and 100.

<p>The code for this is: </p>
<code>import random</code>  
<code>secret_number = random.randint(1,100)</code>

<p>We want the user to guess a number, and we will tell them if their guess is too high or too low (or just right!).</p>

It should go like this:
<blockquote><p>Guess a number between 1 and 100
57</p>
<p>You guessed 57, which is too low</p>
<p>Guess a number between 58 and 100</p>
</blockquote>




