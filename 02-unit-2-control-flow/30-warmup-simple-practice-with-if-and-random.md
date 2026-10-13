##Practice with if and the <code>random</code> module##

###The <code>random</code> module###

<p>To practice with <code>elif</code>, we are going to use the [<code>random</code> module](https://docs.python.org/3/library/random.html).</p>

<p> <i>A <u>module</u> is basically a bunch of related code saved in a file</i> [(source)](https://learnpython.com/blog/python-modules-packages-libraries-frameworks/). We will use modules and packages to "grab" code from elsewhere on the internet so that we don't have to (for example) figure out for ourselves how to print random numbers. You will eventually be able to group your own code if you would like. Python "knows" where to find a module or a package as long as you configure your file correctly.</p>

<p>To start, you need to know the name of your module and the name of the function, method, or other tool that you want to use in that module</p>

<p>For this exercise, you need to know the module's name is <code>random</code> and the method you're looking for is <code>.randint()</code>.</p>

```
import random

my_num  = random.randint(1,50)
print(my_num)
```

* <code>import random</code> "tells" Python where to look for the code (on the internet or on your computer).
* <code>.randint()</code> is a <i>method</i> which does the work of coming up with random numbers.
* <code>random.randint(1,50)</code> generates a random number between 1 and 50, including 1 and 50.

###if/else and elif###

<p>Let's use that to generate a random number between 1 and 50. Follow the directions in the comments below to create a list of if and elif statements.</p>

```python.run
import random

my_num  = random.randint(1,50)
print(my_num)

#write an if statement for numbers greater than 35
  print("That's bigger than 35")
#write an elif statement for numbers greater than 25 but less than or equal to 35
  print("That's bigger than 25 but less than or equal to 35")
#write an elif statement for numbers greater than 10 but less than or equal to 25

#print a statement about the output
else:
  print("That's less than or equal to 10")
```
<p><code>if</code> will only run if the condition is true.</p>
<p><code>else</code> will run otherwise.</p>
<p><code>if</code> and <code>else</code> will never both run.</p>
<p>If you need to run code without anything filled in inside an indented block, use <code>pass</code>
