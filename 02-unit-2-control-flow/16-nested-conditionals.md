
<h1>5.8. Nested Conditionals<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/nested-conditionals.html#nested-conditionals" title="Permalink to this headline">¶</a></h1>
<p>By using an <code class="docutils literal notranslate"><span class="pre">if/else</span></code> statement, we produce two branches for our code to
follow. We can add more branches to our program flow by combining conditionals.</p>
<p>Let’s see how this works by solving the following problem:</p>
<h4>Example:</h4>
<blockquote><p>Write a program that:</p>
<ol class="last arabic simple">
<li>Prompts the user to enter a whole number.</li>
<li>If the number is odd, print nothing.</li>
<li>If the number is even, print “EVEN!” If the number is also positive,
print “POSITIVE”.</li>
</ol>
</blockquote>

<p>Our first attempt at a solution might look like this:</p>

```
entry = int(input('Enter a whole number: '))

if entry%2 == 0:
   print("EVEN!")

if entry > 0:
   print("POSITIVE")
```
<p><strong>Console Output:</strong></p>

```
Enter a whole number: 7

POSITIVE
```

<p>When we enter <code class="docutils literal notranslate"><span class="pre">7</span></code> in the prompt, we want the program to print nothing. However,
we see the output <code class="docutils literal notranslate"><span class="pre">POSITIVE</span></code>. The code doesn’t work as we want. Why not?</p>
<p>Written this way, the two conditionals are separate from each other. The result
from one has no influence on the other. Checking <code class="docutils literal notranslate"><span class="pre">entry</span></code> as even or odd works
fine on its own. However, the second check gets carried out whether or not
<code class="docutils literal notranslate"><span class="pre">entry%2</span> <span class="pre">==</span> <span class="pre">0</span></code> is <code class="docutils literal notranslate"><span class="pre">True</span></code> or <code class="docutils literal notranslate"><span class="pre">False</span></code>. <a class="reference internal" href="conditionals.html#if"><span class="std std-ref">Remember</span></a>, the <code class="docutils literal notranslate"><span class="pre">if</span></code> condition
does not apply after the first unindented line.</p>
<p id="index-0">We want to check if <code class="docutils literal notranslate"><span class="pre">entry</span></code> is positive ONLY IF the number is even. To do this, we need to put the second conditional <strong>inside</strong> the first. This code
structure is called a <strong>nested conditional</strong>. The result of the first conditional determines whether or not to consider the second.</p>


<h4>Try It!</h4>
<p>Run this code several times and choose different values for <code class="docutils literal notranslate"><span class="pre">entry</span></code> (even, odd, positive, negative) to prove that it works as desired. Nice, huh?</p> 

```python.run
entry = int(input('Enter a whole number: '))

if entry%2 == 0 :
  print("EVEN!")

  if entry > 0:
    print("POSITIVE")

# Try removing the indentation for lines 6 & 7 to see how the output changes!
```
<p>Notice that when we put one conditional inside another, the body of the nested conditional is indented by two levels rather than one. In Python, the indentation of an <code class="docutils literal notranslate"><span class="pre">if</span></code> statement determines if it is nested. For an <code class="docutils literal notranslate"><span class="pre">if</span></code> statement to run inside another, it must be indented more than the outer conditional.</p>


<h2>5.8.1. Nesting Also Works With <code class="docutils literal notranslate"><span class="pre">else</span></code><a class="headerlink" href="#https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/nested-conditionals.html#nesting-also-works-with-else" title="Permalink to this headline">¶</a></h2>
<p>In the examples above, we left out the <code class="docutils literal notranslate"><span class="pre">else</span></code> clauses from the conditionals. Let’s take nesting a step further by including <code class="docutils literal notranslate"><span class="pre">else</span></code> clauses:</p>


<h4>Try It!</h4>
<p><strong>PREDICT</strong>: What will this program print for the following words?</p>
<blockquote>
<ol class="arabic simple">
<li><code class="docutils literal notranslate"><span class="pre">the</span></code></li>
<li><code class="docutils literal notranslate"><span class="pre">kale</span></code></li>
<li><code class="docutils literal notranslate"><span class="pre">rutabaga</span></code></li>
</ol>
</blockquote>

<p class="last"><strong>DISCOVER</strong>: Run the program to check your predictions.</p>

```python.run
word = input('Please enter a word: ')

if len(word) == 4:
  print("What did your mom tell you about using 4-letter words?")
else:
  if len(word) < 4:
    print("You can think of a longer word than that!")
  else:
    print("Excellent word!")
```
<h4>Tip:</h4>
<p class="last">In Python, the amount of indentation tells us exactly which <code class="docutils literal notranslate"><span class="pre">else</span></code> clause belongs to which <code class="docutils literal notranslate"><span class="pre">if</span></code> statement.</p>


<p>This diagram shows the <strong>flow of control</strong> for this program:</p>
![Nested Conditional Control Flow](https://education.launchcode.org/lchs/_images/nested-control-flow.png)
<h2>5.8.2. Check Your Understanding<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/nested-conditionals.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
[Now complete the 5.8.2 CYU](https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/nested-conditionals.html#check-your-understanding)