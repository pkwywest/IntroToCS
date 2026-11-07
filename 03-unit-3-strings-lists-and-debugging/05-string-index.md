
<h1>7.2. Bracket Notation<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/bracket-notation.html#bracket-notation" title="Permalink to this headline">¶</a></h1>
<span class="target" id="index-0"></span><p id="index-1">Strings are <strong>ordered</strong> collections of characters, and this gives us a nice
mental model for how they are put together. Each character has its own specific
location within a string. We call this location the <strong>index</strong>.</p>
<p>Consider the string <code class="docutils literal notranslate"><span class="pre">'Go</span> <span class="pre">Python!'</span></code> The first character, <code class="docutils literal notranslate"><span class="pre">'G'</span></code>, has an index
value of 0, the first <code class="docutils literal notranslate"><span class="pre">'o'</span></code> has index 1, the space <code class="docutils literal notranslate"><span class="pre">'</span> <span class="pre">'</span></code> has index 2, and
so on. Index values are integers representing the position of a character
within a given string.</p>
![The string 'Go Python!' with index values labeled below each character.](https://education.launchcode.org/lchs/_images/index-figure.png)

<p class="caption"><span class="caption-text">The index values of a string.</span></p>

<p id="index-2">Note that this is another example of <strong>zero-based indexing</strong>. The count begins
with the value 0.</p>

<h2>7.2.1. Access One Character<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/bracket-notation.html#access-one-character" title="Permalink to this headline">¶</a></h2>
<p id="index-3"><strong>Bracket notation</strong> is the special syntax that allows us to access the single
characters that make up a string. To access a character, we use the syntax:</p>
<pre><span></span><span class="n">some_string</span><span class="p">[</span><span class="n">index</span><span class="p">]</span>
</pre>
<p>where <code class="docutils literal notranslate"><span class="pre">index</span></code> is the position of the character we want.</p>
<p>The expression <code class="docutils literal notranslate"><span class="pre">'school'[2]</span></code> selects the character at index <code class="docutils literal notranslate"><span class="pre">2</span></code> and creates
a new string containing just that one character.</p>
<p>With zero-based indexing, the letter at index 0 of <code class="docutils literal notranslate"><span class="pre">'school'</span></code> is <code class="docutils literal notranslate"><span class="pre">'s'</span></code>. So
at position [2] we have the letter <code class="docutils literal notranslate"><span class="pre">'h'</span></code>.</p>

<h4>Try It!</h4>
<p>Predict which letters will be printed to the console. Check your answers by
clicking <strong>Run</strong>. Remember that with zero-based indexing, the <strong>first</strong>
character always has an index value of <code class="docutils literal notranslate"><span class="pre">0</span></code>.</p>

```python.run
this_string = 'Zero-based indexing!'
      
print(this_string[3])

print('Alphabet soup'[5])
```
<p>Now try the following:</p>
<ol class="last arabic simple">
<li>Change the index values in lines 3 and 5 to see how they affect the
output.</li>
<li>Enter <code class="docutils literal notranslate"><span class="pre">40</span></code> into the brackets in line 3. What happens when you use an
index value that is larger than the length of the string?</li>
<li>Replace <code class="docutils literal notranslate"><span class="pre">40</span></code> inside the brackets with a negative number, like <code class="docutils literal notranslate"><span class="pre">-1</span></code>.
What happens?</li>
</ol>

<p>In step 2 above, <code class="docutils literal notranslate"><span class="pre">this_string[40]</span></code> causes an <strong>index out of range</strong> error.
This happens anytime we try to reference an index location that does not exist
in the string.</p>
<p>We will discuss what a negative index value returns in step 3 shortly.</p>


<h3>7.2.1.1. Expressions for <code class="docutils literal notranslate"><span class="pre">index</span></code><a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/bracket-notation.html#expressions-for-index" title="Permalink to this headline">¶</a></h3>
<p>If we want to access the <strong>last</strong> character in a string, we need to know its
index value. How can we find this number without having to count all of the
characters?</p>
<p>An index value must either be an integer—like 0, 1, 2, etc.—or an
expression that evaluates to an integer.</p>
<p>Recall that we can use the <code class="docutils literal notranslate"><span class="pre">len()</span></code> function to return the number of
characters in a string.</p>
<h4>Example: </h4>
<pre><span></span><span class="n">this_string</span> <span class="o">=</span> <span class="s1">'Zero-based indexing!'</span>

<span class="nb">print</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">this_string</span><span class="p">))</span>
</pre>
<h4>Console Output</h4>
<pre><span></span>20
</pre>
<p class="last"><code class="docutils literal notranslate"><span class="pre">len(this_string)</span></code> evaluates to 20, and that value gets printed to the
console.</p>

<p>In the <strong>Try It</strong> example above, replace <code class="docutils literal notranslate"><span class="pre">print(this_string[3])</span></code> with
<code class="docutils literal notranslate"><span class="pre">print(this_string[len(this_string)])</span></code>.</p>
<p>Wait…what? We got an <strong>index out of range</strong> error, but we KNOW that
<code class="docutils literal notranslate"><span class="pre">this_string</span></code> is 20 characters long!</p>
<p>The reason is, once again, zero-based indexing. Since we start counting index
values at <code class="docutils literal notranslate"><span class="pre">0</span></code>, the 20th character has an index value of <code class="docutils literal notranslate"><span class="pre">19</span></code>.</p>

<h4>Tip: </h4>
<p>We can access the last character of the string and avoid the out of range error
by using:</p>
<pre><span></span><span class="nb">print</span><span class="p">(</span><span class="n">this_string</span><span class="p">[</span><span class="nb">len</span><span class="p">(</span><span class="n">this_string</span><span class="p">)</span> <span class="o">-</span> <span class="mi">1</span><span class="p">])</span>
</pre>
<p class="last">The expression <code class="docutils literal notranslate"><span class="pre">len(this_string)</span> <span class="pre">-</span> <span class="pre">1</span></code> evaluates to <code class="docutils literal notranslate"><span class="pre">19</span></code>, and
<code class="docutils literal notranslate"><span class="pre">this_string[19]</span></code> is the last character (<code class="docutils literal notranslate"><span class="pre">'!'</span></code>).</p>

<h2>7.2.2. Negative Index Values<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/bracket-notation.html#negative-index-values" title="Permalink to this headline">¶</a></h2>
<p>Consider the string <code class="docutils literal notranslate"><span class="pre">'Go</span> <span class="pre">Python!'</span></code> again. From left to right, the characters
take the index values 0 - 9.</p>
<p>Python also allows us to use index values that move from the end of the string
to the beginning (right to left). In this case, the index values are
<strong>negative</strong> integers.</p>
!["The string &quot;Go Python!&quot; with positive and negative index values shown." ](https://education.launchcode.org/lchs/_images/full-string-index.png)

<p class="caption"><span class="caption-text">The positive and negative index values of a string.</span></p>

<p>Note that when we move from right to left, the index values start with <code class="docutils literal notranslate"><span class="pre">-1</span></code>.</p>

<h3>7.2.2.1. Try It!<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/bracket-notation.html#try-it" title="Permalink to this headline">¶</a></h3>
<p>Return to the <a  href="https://education.launchcode.org/lchs/chapters/strings/bracket-notation.html#string-index-try-it"><span class="std std-ref">editor above</span></a> and do the following:</p>
<ol class="arabic simple">
<li>Use a negative index to print the character <code class="docutils literal notranslate"><span class="pre">'x'</span></code> from the string
<code class="docutils literal notranslate"><span class="pre">Zero-based</span> <span class="pre">indexing!</span></code></li>
<li>What is the smallest negative number that gives an <strong>index out of range</strong>
error? In this case, “smallest” means “closest to zero”.</li>
<li><code class="docutils literal notranslate"><span class="pre">this_string[len(this_string)]</span></code> throws an error. What about
<code class="docutils literal notranslate"><span class="pre">this_string[-len(this_string)]</span></code>?</li>
</ol>

<h2>7.2.3. Check Your Understanding<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/bracket-notation.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
<p>Go to [the textbook](https://education.launchcode.org/lchs/chapters/strings/bracket-notation.html#check-your-understanding) to CYU