
<h1>5.9. Chained Conditionals<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/chained-conditionals.html#chained-conditionals" title="Permalink to this headline">¶</a></h1>
<p id="index-0">A <strong>chained conditional</strong> consists of a series of checks that are evaluated one after the other. If one check in the series evaluates to <code class="docutils literal notranslate"><span class="pre">True</span></code>, then all of the following checks are ignored.</p>

<h2>5.9.1. <code class="docutils literal notranslate"><span class="pre">elif</span></code> Statements<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/chained-conditionals.html#elif-statements" title="Permalink to this headline">¶</a></h2>
<p id="index-1"><code class="docutils literal notranslate"><span class="pre">If/else</span></code> statements provide two alternative paths. A single condition determines which path to follow. We can build more complex conditionals using an <strong>elif</strong> clause. <code class="docutils literal notranslate"><span class="pre">elif</span></code> stands for <i>else if</i>, and it allows us to include more conditions and code blocks. This leads to more branches for our code to follow.</p>

<h4>Example:</h4>
```
num = 10
other_num = 20

if num > other_num:
   print(num, "is greater than", other_num)
elif num < other_num:
   print(num, "is less than", other_num)
else:
   print(num, "is equal to", other_num)
```
<p><strong>Console Output</strong></p>

```
10 is less than 20
```

<p><strong>Summary:</strong></p>
<ol class="arabic simple">
<li>Line 4 begins the chained conditional. The boolean expression <code class="docutils literal notranslate"><span class="pre">num</span> <span class="pre">&gt;</span> <span class="pre">other_num</span></code>
returns <code class="docutils literal notranslate"><span class="pre">False</span></code>, since 10 is not greater than 20. This causes line 5 to be
skipped.</li>
<li>Line 6 contains the <code class="docutils literal notranslate"><span class="pre">elif</span></code> statement. The boolean expression
<code class="docutils literal notranslate"><span class="pre">num</span> <span class="pre">&lt;</span> <span class="pre">other_num</span></code> returns <code class="docutils literal notranslate"><span class="pre">True</span></code>, since 10 is less than 20. This
triggers line 7.</li>
<li>The code block for the <code class="docutils literal notranslate"><span class="pre">else</span></code> clause (line 9) is skipped, because one of
the conditions above it was true.</li>
</ol>
<h4>Note:</h4>
<p class="last">Just like with a simple <code class="docutils literal notranslate"><span class="pre">if</span></code> statement, the <code class="docutils literal notranslate"><span class="pre">else</span></code> clause is also optional for <code class="docutils literal notranslate"><span class="pre">elif</span></code> statements. In the example above, removing lines 8 &amp; 9 will not break anything. However, the program will not print anything when <code class="docutils literal notranslate"><span class="pre">num</span></code> equals <code class="docutils literal notranslate"><span class="pre">other_num</span></code>, since the <code class="docutils literal notranslate"><span class="pre">if</span></code> and <code class="docutils literal notranslate"><span class="pre">elif</span></code> conditions both return <code class="docutils literal notranslate"><span class="pre">False</span></code>.</p>

<h3>5.9.1.1. Multiple <code class="docutils literal notranslate"><span class="pre">elif</span></code> Statements<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/chained-conditionals.html#multiple-elif-statements" title="Permalink to this headline">¶</a></h3>
<p>We can include more than one <code class="docutils literal notranslate"><span class="pre">elif</span></code> statement within a conditional. For example, the following code sample prints different messages depending on the first character in a string.</p>

<h4>Example</h4>
```python.run
character = 'P'
lowercase = 'abcdefghijklmnopqrstuvwxyz'
uppercase = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
digits = '0123456789'

if character in lowercase:
   print('{} is a lowercase letter.'.format(character))
elif character in uppercase:
   print('{} is an UPPERCASE letter.'.format(character))
elif character in digits:
   print('{} is a number.'.format(character))
else:
   print('&**%#!, {} is a punctuation mark or a space.'.format(character))
```

<p>We can easily add more <code class="docutils literal notranslate"><span class="pre">elif</span></code> statements to the conditional if we need to
perform more checks. This gives us a huge amount of flexibility if we decide to modify the program later.</p>
<p>Here are some rules for building <code class="docutils literal notranslate"><span class="pre">if/elif/else</span></code> statements:</p>
<ol class="arabic simple">
<li>Order is important. The <code class="docutils literal notranslate"><span class="pre">if</span></code> statement comes first, then the <code class="docutils literal notranslate"><span class="pre">elif</span></code> statements, and finally the <code class="docutils literal notranslate"><span class="pre">else</span></code>.</li>
<li>The <code class="docutils literal notranslate"><span class="pre">if</span></code> statement and code block are required. The <code class="docutils literal notranslate"><span class="pre">elif</span></code> and <code class="docutils literal notranslate"><span class="pre">else</span></code> clauses are optional.</li>
<li>Conditionals contain only ONE <code class="docutils literal notranslate"><span class="pre">if</span></code> statement and only ONE <code class="docutils literal notranslate"><span class="pre">else</span></code> (if used).</li>
<li>Multiple <code class="docutils literal notranslate"><span class="pre">elif</span></code> statements are allowed after the <code class="docutils literal notranslate"><span class="pre">if</span></code> statement, but they must come before the <code class="docutils literal notranslate"><span class="pre">else</span></code> clause.</li>
</ol>
<p>No matter how long we make a chained conditional, <strong>no more than one</strong> of the code blocks will run.</p>
<h4>Example:</h4>
```
num = 10;
other_num = 20;

if num > other_num:
   print(num, "is greater than", other_num)
elif num < other_num:
   print(num, "is less than", other_num)
elif num % 5 == 0:
   print(num, "is divisible by 5")
elif num % 2 == 0:
   print(num, "is even")
```


<p><strong>Console Output</strong></p>
<pre><span></span>10 is less than 20
</pre>
<p>Even though both of the conditions <code class="docutils literal notranslate"><span class="pre">num</span> <span class="pre">%</span> <span class="pre">5</span> <span class="pre">==</span> <span class="pre">0</span></code> and <code class="docutils literal notranslate"><span class="pre">num</span> <span class="pre">%</span> <span class="pre">2</span> <span class="pre">==</span> <span class="pre">0</span></code>
evaluate to <code class="docutils literal notranslate"><span class="pre">True</span></code>, neither line 9 nor 11 runs. Since line 6 is satisfied
first, the rest of the conditional is skipped.</p>

<h2>5.9.2. Nested vs. Chained Conditionals<a class="headerlink" href="#https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/chained-conditionals.html#nested-vs-chained-conditionals" title="Permalink to this headline">¶</a></h2>
<p>On the previous page, we used a nested conditional to print different outputs based on the length of a word. We can accomplish the same result with a chained conditional.</p>
<h4>Example</h4>
<p>Here is the nested conditional again:</p>

```
word = input('Please enter a word: ')

if len(word) == 4:
  print("What did your mom tell you about using 4-letter words?")
else:
  if len(word) < 4:
    print("You can think of a longer word than that!")
  else:
    print("Excellent word!")
```

<p>The following chained conditional produces the same result:</p>

```
word = input('Please enter a word: ')

if len(word) == 4:
   print("What did your mom tell you about using 4-letter words?")
elif len(word) < 4:
   print("You can think of a longer word than that!")
else:
   print("Excellent word!")
```
<p>Often, you can use a nested conditional or a chained conditional to solve the
same problem. Which one you choose depends on your personal preference, but
you should always use the option that makes your code easier for others to
read.</p>
<h4>Example</h4>
<p>Nesting one conditional inside of another performs a <em>check within a check</em>,
and we can do this any number of times.</p>
```
if condition_1:
   # code here

   if condition_2:
      # code here

      if condition_3:
         # code here
      else:
         # code here

   else:
      # code here

else:
   # code here
```
<p>Perhaps you see the problem with nesting more than once or twice. The code
quickly gets very difficult to read and follow.</p>
<p>Even though we COULD code a check within a check within a check within a check
within a check (etc.), we really SHOULDN’T. In most instances, we can
make our code more readable by using chained conditionals and/or logical
operators in place of nested conditionals.</p>

<h2>5.9.3. Check Your Understanding<a class="headerlink" href="#https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/chained-conditionals.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
[Go to 5.9.3 in the textbook to CYU](https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/chained-conditionals.html#check-your-understanding)