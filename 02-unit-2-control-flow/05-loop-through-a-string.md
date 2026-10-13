
<h1>6.5. Loop Through a String <a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/iterating-over-collections.html#loop-through-a-string" title="Permalink to this headline">¶</a></h1>
<p>The <code>range</code> command assigns the loop variable a new integer value each time the loop repeats. What if we want to assign the variable something <strong>other</strong> than whole numbers?</p>  

<h2>6.5.1. Characters Instead of Integers<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/iterating-over-collections.html#characters-instead-of-integers" title="Permalink to this headline">¶</a></h2>   

<p>Recall that a string is a series of characters enclosed in quotes, like
<code>'Hello,World!'</code> or <code>"Python"</code>. Just like <code class="docutils literal notranslate">range</code> assigns a new integer to the loop variable, we can set up a <code >for</code> loop to assign different characters from a string.</p>
<p>Run the following program to see how this works:</p>  

```python.run
# Instead of 'range' use a string:
for character in 'Hello, World!':
  print(character)

# We can also use a variable!
sentence = "This is a string."
for char in sentence:
  print(char)
```
<p>Some points to notice:</p>
<ol class="arabic simple">
<li>In the <code class="docutils literal notranslate"><span class="pre">for</span></code> statement, a string (or a variable containing a string)
replaces <code class="docutils literal notranslate"><span class="pre">range</span></code>.</li>
<li>The first time the loop runs, the loop variable gets assigned the first
character in the string (<code class="docutils literal notranslate"><span class="pre">character</span> <span class="pre">=</span> <span class="pre">'H'</span></code> or <code class="docutils literal notranslate"><span class="pre">char</span> <span class="pre">=</span> <span class="pre">'T'</span></code>).</li>
<li>Each time the loop repeats, the variable holds the next character in the
string.</li>
<li>Unlike <code class="docutils literal notranslate"><span class="pre">range(n)</span></code>, which does NOT assign the value of <code class="docutils literal notranslate"><span class="pre">n</span></code> to the loop
variable, the last character in the string IS used.</li>
<li>Once Python reaches the end of the string, the loop ends.</li>
</ol>

<h2>6.5.2. Characters Another Way<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/iterating-over-collections.html#characters-another-way" title="Permalink to this headline">¶</a></h2>
<p>Take a look at the following code and its output:</p>
<h4>Example:</h4>
<pre>word = 'Python'

<span >print</span><span>(</span><span>word</span><span>)</span>
<span class="nb">print</span><span class="p">(</span><span class="n">word</span><span class="p">[</span><span class="mi">0</span><span class="p">])</span>
<span class="nb">print</span><span class="p">(</span><span class="n">word</span><span class="p">[</span><span class="mi">1</span><span class="p">])</span>
<span class="nb">print</span><span class="p">(</span><span class="n">word</span><span class="p">[</span><span class="mi">5</span><span class="p">])</span>
</pre>

<p><strong>Console Output</strong></p>
<pre><span></span>Python
P
y
n
</pre>
<p>Notice how lines 4 - 6 each print a single character from the string.
<code class="docutils literal notranslate"><span class="pre">print(word[0])</span></code> displays only the first letter (<code class="docutils literal notranslate"><span class="pre">P</span></code>). <code class="docutils literal notranslate"><span class="pre">word[1]</span></code> prints
the second character, and <code class="docutils literal notranslate"><span class="pre">word[5]</span></code> prints the last.</p>
<p id="index-0">We will explore strings in more detail in a later chapter. For now, we just need to recognize that every character in a string has an <strong>index</strong>. An index is a number that tells us the location of a character in the string.</p>
<p>Like <code class="docutils literal notranslate"><span class="pre">range</span></code>, the index values of a string start counting at <code class="docutils literal notranslate"><span class="pre">0</span></code>.</p>
![Diagram showing the index values of a string.](https://education.launchcode.org/lchs/_images/string-index.png)
<img alt="" src="https://education.launchcode.org/lchs/_images/string-index.png">
<p class="caption"><span class="caption-text">The index values of a string.</span></p>

<p>Indexes provide a different way to loop through a string:</p>


<h4>Example:</h4>
```python.run
# Try the suggestions given in the text.
# Be sure to modify the code to prevent 'index out of range' errors.
word = 'Python'

for index in range(6):
  print(word[index])
```

<p>Some items to note:</p>
<ol class="last arabic simple">
<li>By using <code class="docutils literal notranslate"><span class="pre">range(6)</span></code>, the <code class="docutils literal notranslate"><span class="pre">index</span></code> variable takes values from 0 - 5.</li>
<li><code class="docutils literal notranslate"><span class="pre">word[index]</span></code> refers to the character in the string at position <code class="docutils literal notranslate"><span class="pre">index</span></code>.</li>
<li>As written, the loop only displays characters up to index 5.<ul>
<li>Try replacing the string with a longer one.</li>
</ul>
</li>
<li>If we replace the string with a shorter one, we get an error! For
<code class="docutils literal notranslate"><span class="pre">word[5]</span></code> to work, there must be a character at index 5.</li>
<li>To prevent “index out of range” errors in this loop, we should NOT use
a specific number inside <code class="docutils literal notranslate"><span class="pre">range</span></code>.</li>
<li>Replace <code class="docutils literal notranslate"><span class="pre">range(6)</span></code> with <code class="docutils literal notranslate"><span class="pre">range(len(word))</span></code>. <code class="docutils literal notranslate"><span class="pre">len(word)</span></code> always returns
the length of the current string, so changing that string will not break the
loop.</li>
</ol>

<h2>6.5.3. Check Your Understanding<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/iterating-over-collections.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>

Go to [the textbook](https://education.launchcode.org/lchs/chapters/loops/iterating-over-collections.html#check-your-understanding) to CYU.
