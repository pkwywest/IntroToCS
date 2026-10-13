<span class="section" id="the-accumulator-pattern">
<span id="accumulator-pattern"></span><h1><span class="section-number">6.7. </span>The Accumulator Pattern<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/accumulator-pattern.html#the-accumulator-pattern" title="Permalink to this headline">¶</a></h1>
<p>The <strong> Accumulator Pattern </strong>
<span class="section" id="keeping-a-running-total">
<h2><span class="section-number">6.7.1. </span>Keeping a Running Total<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/accumulator-pattern.html#keeping-a-running-total" title="Permalink to this headline">¶</a></h2>
<p>Assume you are working at a theater, and your job is to count how many people
walk through the front door. To help you keep track of the total, your boss
gives you a counting tool. Every time a person walks in, you push a button and
<i>CLICK</i>, the total displayed on the tool increases by 1.</p>
<p id="index-1">This is an example of the <strong>accumulator pattern</strong>. Every time a particular
event occurs, the value of a running total gets updated.</p>
<p>In programming, the accumulator pattern occurs VERY often. The key pieces to
this pattern include:</p>
<ol class="arabic simple">
<li>A variable that starts at some basic value. For numbers, this value is
usually <code class="docutils literal notranslate"><span class="pre">0</span></code> or <code class="docutils literal notranslate"><span class="pre">1</span></code>. For the <code class="docutils literal notranslate"><span class="pre">str</span></code> data type, begin with the empty
string, <code class="docutils literal notranslate"><span class="pre">""</span></code> or <code class="docutils literal notranslate"><span class="pre">''</span></code>.</li>
<li>A loop.</li>
<li>Inside the loop, the value of the variable steadily increases (or decreases)
with each iteration.</li>
</ol>
<p>Let’s look at some code to see how the accumulator pattern works.</p>
<span class="section" id="adding-1-num">
<h3><span class="section-number">6.7.1.1. </span>Adding <code class="docutils literal notranslate"><span class="pre">1...num</span></code><a class="headerlink" href="#https://education.launchcode.org/lchs/chapters/loops/accumulator-pattern.html#adding-1-num" title="Permalink to this headline">¶</a></h3>
<p>Let’s write a program that adds up the numbers from 1 to <code class="docutils literal notranslate"><span class="pre">num</span></code>, where the
variable <code class="docutils literal notranslate"><span class="pre">num</span></code> stores some integer.</p>
<p>If we did this with pencil and paper, finding the sum might look like this
when <code class="docutils literal notranslate"><span class="pre">num</span> <span class="pre">=</span> <span class="pre">6</span></code>:</p>
<span class="highlight-none notranslate"><span class="highlight"><pre><span></span>(1 + 2) + 3 + 4 + 5 + 6   # Calculate 1 + 2
(3 + 3) + 4 + 5 + 6       # Calculate 3 + 3
(6 + 4) + 5 + 6           # Calculate 6 + 4
(10 + 5) + 6              # Calculate 10 + 5
(15 + 6)                  # Calculate 15 + 6
21                        # Final result!
</pre></span>
</span>
<p>In each step, the <i>running total</i> is the first number, and it gets added to the
next value in the series. As we move down the steps, we see the total increase
from 1 to 3 to 6 etc.</p>
<p>For larger values of <code class="docutils literal notranslate"><span class="pre">num</span></code>, solving by hand gets tedious really fast. Loops
to the rescue!</p>
<span class="admonition-example admonition alert alert-info">
<p class="first admonition-title"><i><h4>Example</h4></i></p>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="code"><span class="highlight"><pre><span></span><span class="n">num</span> <span class="o">=</span> <span class="mi">6</span>
<span class="n">total</span> <span class="o">=</span> <span class="mi">0</span>

<span class="k">for</span> <span class="n">integer</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">1</span><span class="p">,</span> <span class="n">num</span><span class="o">+</span><span class="mi">1</span><span class="p">):</span>
   <span class="n">total</span> <span class="o">+=</span> <span class="n">integer</span>

<span class="nb">print</span><span class="p">(</span><span class="n">total</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<p><strong>Console Output</strong></p>
<span class="highlight-none notranslate"><span class="highlight"><pre><span></span>21
</pre></span>
</span>
<ol class="last arabic simple">
<li>In line 2, we assign a value of <code class="docutils literal notranslate"><span class="pre">0</span></code> to the variable <code class="docutils literal notranslate"><span class="pre">total</span></code>.</li>
<li>Each time the loop repeats, the loop variable <code class="docutils literal notranslate"><span class="pre">integer</span></code> is assigned a
new, higher value (1 to 6).</li>
<li>Each time line 5 runs, the current value of <code class="docutils literal notranslate"><span class="pre">integer</span></code> is added to
<code class="docutils literal notranslate"><span class="pre">total</span></code>.</li>
<li>Once the loop ends, <code class="docutils literal notranslate"><span class="pre">total</span></code> contains the sum of all the individual
values.</li>
</ol>
</span>
<span class="admonition-note admonition alert alert-info">
<p class="first admonition-title"><i></i><h4>Note:</h4></p>
<p class="last">Recall that with <code class="docutils literal notranslate"><span class="pre">range(start,</span> <span class="pre">end)</span></code>, the loop variable takes each value
from <code class="docutils literal notranslate"><span class="pre">start</span></code> up to but NOT including <code class="docutils literal notranslate"><span class="pre">end</span></code>. This is why line 4 uses
<code class="docutils literal notranslate"><span class="pre">range(1,</span> <span class="pre">num+1)</span></code>. We want to include the value of <code class="docutils literal notranslate"><span class="pre">num</span></code> as part of the
iteration.</p>
</span>
<p>The loop carries out the same basic algorithm that we used to solve
<code class="docutils literal notranslate"><span class="pre">1</span> <span class="pre">+</span> <span class="pre">2</span> <span class="pre">+</span> <span class="pre">3</span> <span class="pre">+</span> <span class="pre">4</span> <span class="pre">+</span> <span class="pre">5</span> <span class="pre">+</span> <span class="pre">6</span></code> by hand. When we do this on paper, we usually do not
write down a running total for simple steps like 1 + 2. With programming,
however, we must store this total in a variable.</p>
<span class="target" id="index-2"></span><p id="index-3">The variable <code class="docutils literal notranslate"><span class="pre">total</span></code> is called the <strong>accumulator</strong>, which is a fancy way of
saying that it gathers up all the individual integers one by one.</p>
<span class="admonition-tip admonition alert alert-info">
<p class="first admonition-title"><i class="fas fa-lightbulb" aria-hidden="true"></i>Tip</p>
<p class="last">The key to using the accumulator pattern successfully is to define the
accumulator variable <i>before</i> you start the loop. Once inside the loop,
update the variable.</p>
</span>
</span>
<span class="section" id="building-a-string">
<h3><span class="section-number">6.7.1.2. </span>Building a String<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/accumulator-pattern.html#building-a-string" title="Permalink to this headline">¶</a></h3>
<p>The accumulator pattern also works on strings.</p>
<p>In the example below, we build a new string that contains only the vowels found
in a different string.</p>
<span class="admonition-try-it admonition alert alert-info">
<p class="first admonition-title"><i ></i><h4>Try It</h4></p>
<p>Follow the given steps to build the program!</p>
<ol class="arabic">
<li><p class="first">On line 3, define a variable called <code class="docutils literal notranslate"><span class="pre">only_vowels</span></code> and assign it the empty
string, <code class="docutils literal notranslate"><span class="pre">''</span></code>. This will be the <i>accumulator</i>, and it will get larger as
the loop runs.</p>
</li>
<li><p class="first">On line 5, set up a <code class="docutils literal notranslate"><span class="pre">for</span></code> statement to loop through the characters in
<code class="docutils literal notranslate"><span class="pre">some_text</span></code>.</p>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenodiv"><pre>5</pre></span></td><td class="code"><span class="highlight"><pre><span></span><span class="k">for</span> <span class="n">character</span> <span class="ow">in</span> <span class="n">some_text</span><span class="p">:</span>
</pre></span>
</td></tr></tbody></table></span>
</li>
<li><p class="first">Inside the loop, we want to check if <code class="docutils literal notranslate"><span class="pre">character</span></code> is a vowel. If
<code class="docutils literal notranslate"><span class="pre">True</span></code>, add <code class="docutils literal notranslate"><span class="pre">character</span></code> to <code class="docutils literal notranslate"><span class="pre">only_vowels</span></code>. If <code class="docutils literal notranslate"><span class="pre">False</span></code>, do not
update <code class="docutils literal notranslate"><span class="pre">only_vowels</span></code>. Paste this code into the loop. Remember to
indent!</p>
<span class="highlight-python notranslate"><table class="highlighttable" ><tbody><tr ><td class="linenos"></td><td class="code"><span class="highlight"><pre>if character in 'aeiou':     # Check if char is a lowercase vowel.
   only\_vowels+= character # If True, add char to only\_vowels.

   print(only_vowels)
</pre></span>
</td></tr></tbody></table></span>
</li>
<li><p class="first">The <code class="docutils literal notranslate"><span class="pre">print</span></code> statement displays the value of <code class="docutils literal notranslate"><span class="pre">only_vowels</span></code> each
time it changes, and this allows us to see how the accumulator pattern
works as the loop repeats.</p>
</li>
</ol>
```python.run
# Follow the instructions in the text to build this program!
some_text = "bookkeeper anteater"

```
</span>
<p>Properly done, the program should build up <code class="docutils literal notranslate"><span class="pre">only_vowels</span></code> as follows:</p>
<span class="highlight-none notranslate"><span class="highlight"><pre><span></span>o
oo
ooe
ooee
ooeee
ooeeea
ooeeeae
ooeeeaea
ooeeeaeae
</pre></span>
</span>
<p>Line 7 updates <code class="docutils literal notranslate"><span class="pre">only_vowels</span></code> with the <code class="docutils literal notranslate"><span class="pre">+=</span></code> operator. Each time the
statement runs, it adds a new character to the end of the string stored in the
variable.</p>
<p>Recall that <code class="docutils literal notranslate"><span class="pre">only_vowels</span> <span class="pre">+=</span> <span class="pre">character</span></code> is a shortcut for the longer
expression <code class="docutils literal notranslate"><span class="pre">only_vowels</span> <span class="pre">=</span> <span class="pre">only_vowels</span> <span class="pre">+</span> <span class="pre">character</span></code>. Is the order here
important?</p>
<span class="admonition-try-it admonition alert alert-info">
<p class="first admonition-title"><i class="fas fa-puzzle-piece" aria-hidden="true"></i>Try It!</p>
<p>Replace line 7 with <code class="docutils literal notranslate"><span class="pre">only_vowels</span> <span class="pre">=</span> <span class="pre">character</span> <span class="pre">+</span> <span class="pre">only_vowels</span></code> and run the
program again. What happened?</p>
<p class="last">By changing how we reassign the accumulator variable, we get different
results.</p>
</span>
</span>
</span>
<span class="section" id="reversing-a-string">
<span id="reverse-string"></span><h2><span class="section-number">6.7.2. </span>Reversing a String<a class="headerlink" href="#reversing-a-string" title="Permalink to this headline">¶</a></h2>
<p>Let’s look at another program that takes any string, reverses the characters,
and stores the new result in another variable.</p>
<p>Start by defining two variables—the string we want to reverse and a variable
to store the new string.</p>
<span class="admonition-example admonition alert alert-info">
<p class="first admonition-title"><h4>Example</h4></p>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenodiv"></span></td><td class="code"><span class="highlight"><pre><span></span><span class="n">old_string</span> <span class="o">=</span> <span class="s2">"blue"</span>
<span class="n">reversed_string</span> <span class="o">=</span> <span class="s2">""</span>  <span class="c1"># This is our accumulator variable.</span>
</pre></span>
</td></tr></tbody></table></span>
<p>Next, we loop through all the characters in <code class="docutils literal notranslate"><span class="pre">old_string</span></code>. However, instead of
adding each new character to the end of <code class="docutils literal notranslate"><span class="pre">reversed_string</span></code>, we add it to the
<i>beginning</i>.</p>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenodiv"></span></td><td class="code"><span class="highlight"><pre><span></span><span class="n">old_string</span> <span class="o">=</span> <span class="s2">"blue"</span>
<span class="n">reversed_string</span> <span class="o">=</span> <span class="s2">""</span>  <span class="c1"># This is our accumulator variable.</span>

<span class="k">for</span> <span class="n">char</span> <span class="ow">in</span> <span class="n">old_string</span><span class="p">:</span>
   <span class="n">reversed_string</span> <span class="o">=</span> <span class="n">char</span> <span class="o">+</span> <span class="n">reversed_string</span>
   <span class="c1"># Line 5 adds reversed_string to the end of char.</span>

<span class="nb">print</span><span class="p">(</span><span class="n">reversed_string</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<p><strong>Console Output</strong></p>
<span class="last highlight-none notranslate"><span class="highlight"><pre><span></span>eulb
</pre></span>
</span>
</span>
<p>Let’s break this program down step-by-step. This table shows the values of each
of our variables <i>after</i> each loop iteration.</p>
<table border="0" class="align-default table table-striped" id="id1">
<h5><span class="caption-text">The accumulator pattern, step by step</span><a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/accumulator-pattern.html#id1" title="Permalink to this table">¶</a></h5>

<thead valign="bottom">
<tr class="row-odd"><th class="head">Loop iteration</th>
<th class="head"><code class="docutils literal notranslate"><span class="pre">char</span></code></th>
<th class="head"><code class="docutils literal notranslate"><span class="pre">reversed_string</span></code></th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td>(before first iteration)</td>
<td>not defined</td>
<td><code class="docutils literal notranslate"><span class="pre">""</span></code></td>
</tr>
<tr class="row-odd"><td>1</td>
<td><code class="docutils literal notranslate"><span class="pre">"b"</span></code></td>
<td><code class="docutils literal notranslate"><span class="pre">"b"</span></code></td>
</tr>
<tr class="row-even"><td>2</td>
<td><code class="docutils literal notranslate"><span class="pre">"l"</span></code></td>
<td><code class="docutils literal notranslate"><span class="pre">"lb"</span></code></td>
</tr>
<tr class="row-odd"><td>3</td>
<td><code class="docutils literal notranslate"><span class="pre">"u"</span></code></td>
<td><code class="docutils literal notranslate"><span class="pre">"ulb"</span></code></td>
</tr>
<tr class="row-even"><td>4</td>
<td><code class="docutils literal notranslate"><span class="pre">"e"</span></code></td>
<td><code class="docutils literal notranslate"><span class="pre">"eulb"</span></code></td>
</tr>
</tbody>
</table>
</span>
<span class="section" id="decreasing-total">
<h2><span class="section-number">6.7.3. </span>Decreasing Total<a class="headerlink" href="#decreasing-total" title="Permalink to this headline">¶</a></h2>
<p>The accumulator pattern can also be used to <i>reduce</i> the size of a running
total.</p>
<span class="admonition-example admonition alert alert-info">
<p class="first admonition-title"><i class="fas fa-binoculars" aria-hidden="true"></i>Example</p>
<p>Run the program below several times using different values for <code class="docutils literal notranslate"><span class="pre">total</span></code> and
<code class="docutils literal notranslate"><span class="pre">decrease_by</span></code></p>
<span class="last">
```python.run
# The accumulator pattern can also decrease a running total!
total = 1000
decrease_by = 25

for step in range(10):
  total -= decrease_by

print(total)
```
</span></span>
<span class="admonition-tip admonition alert alert-info">
<p class="first admonition-title"><i class="fas fa-lightbulb" aria-hidden="true"></i>Tip</p>
<p>Any of the operators <code class="docutils literal notranslate"><span class="pre">+=,</span> <span class="pre">-=,</span> <span class="pre">*=,</span> <span class="pre">/=</span></code> can be used in the accumulator
pattern to update the variable.</p>
<p class="last">Which operator you choose depends on the problem you need to solve.</p>
</span>
</span>
<span class="section" id="check-your-understanding">
<h2><span class="section-number">6.7.4. </span>Check Your Understanding<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/accumulator-pattern.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
Go to the textbook to [Check Your Understanding](https://education.launchcode.org/lchs/chapters/loops/accumulator-pattern.html#check-your-understanding)
</span>

