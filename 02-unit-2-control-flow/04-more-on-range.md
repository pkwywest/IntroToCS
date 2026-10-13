**This is where you learned how to start and stop at different number, how to go backwards, and how to go up or down by a certain number.**


<h1>6.3. More on <code class="docutils literal notranslate"><span class="pre">range</span></code><a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/range-options.html#more-on-range" title="Permalink to this headline">¶</a></h1>
<p>In one example from the last section, we used <code class="docutils literal notranslate"><span class="pre">range</span></code> to make the loop run four times:</p>
<pre><span></span><span class="k">for</span> <span class="n">num</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">4</span><span class="p">):</span>
   <span class="nb">print</span><span class="p">(</span><span class="n">num</span><span class="p">)</span>
   <span class="nb">print</span><span class="p">(</span><span class="s2">"Hello"</span> <span class="o"></span> <span class="n">num</span><span class="p">)</span>
</pre>
<p>For each *iteration*, the variable <code class="docutils literal notranslate"><span class="pre">num</span></code> took on a new value (0, 1, 2, or 3).</p>
<p>What if we wanted the loop to use the sequence 1, 2, 3, 4 instead?</p>


<h2>6.3.1. Set Start and End Values<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/range-options.html#set-start-and-end-values" title="Permalink to this headline">¶</a></h2>
<p>Whenever we use <code class="docutils literal notranslate"><span class="pre">range(value)</span></code> in a <code class="docutils literal notranslate"><span class="pre">for</span></code> statement, Python always begins counting with 0. To start counting at a different number, we need to include that value inside the <code class="docutils literal notranslate"><span class="pre">()</span></code> in addition to a stop value.</p>
<p>Instead of <code class="docutils literal notranslate"><span class="pre">range(value)</span></code>, a more detailed version of the keyword is <code class="docutils literal notranslate"><span class="pre">range(start\_value,</span> <span class="pre">end_value)</span></code>. The starting value is included in the
counting for the loop, but the end value is NOT.</p>
<p>If we replaced line 1 in the code above with <code class="docutils literal notranslate"><span class="pre">for</span> <span class="pre">num</span> <span class="pre">in</span> <span class="pre">range(1,</span> <span class="pre">5)</span></code>, then
the loop variable <code class="docutils literal notranslate"><span class="pre">num</span></code> would take values of 1, 2, 3, and 4.</p>

<h4>Try It:</h4> 

<p>What should be the start and end values in <code class="docutils literal notranslate"><span class="pre">range</span></code> to print the following?</p>

<pre>
HelloHello
HelloHelloHello
HelloHelloHelloHello
</pre>

```python.run  
pause = input("Press enter to see if this is the correct code.")  
for num in range(1, 4):  
  print("Hello" * num)  
``` 

<p></p>
<p>Cool, <code class="docutils literal notranslate"><span class="pre">range(start,</span> <span class="pre">stop)</span></code> allows us to count upwards from any number we
want.</p>
<p>What if we want to count DOWN from one value to another? Also, what if we want
to change the loop variable by more than a single unit each iteration?</p>

<h2>6.3.2. Set a Step Value<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/range-options.html#set-a-step-value" title="Permalink to this headline">¶</a></h2>
<p>Suppose we want our loop variable to only be a set of even numbers (e.g. 0, 2,
4, 6…). We want to begin counting at 0 and then increase the loop variable
by 2 units instead of 1.</p>
<p>To make this happen, we need to add one more value inside <code class="docutils literal notranslate"><span class="pre">range</span></code>. This is called the <i>step value</i>, and the function now looks like this:</p>
<p>

```
range(start_value,end_value,step_value)
```

<h4>Examples: </h4>
<p>To count from 0 to 20 by 2’s, use:</p>
<pre><span class="k">for</span> <span class="n">num</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span> <span class="mi">21</span><span class="p">,</span> <span class="mi">2</span><span class="p">)</span>
</pre>  
<p>To count up by 5’s, use:</p>
<pre><span></span><span class="k">for</span> <span class="n">num</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span> <span class="mi">21</span><span class="p">,</span> <span class="mi">5</span><span class="p">)</span> </pre>  

<p>We can even count DOWN from a higher number to a lower one. The step value
just needs to be negative:</p>

<pre><span></span><span class="k">for</span> <span class="n">num</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">50</span><span class="p">,</span> <span class="mi">39</span><span class="p">,</span> <span class="o">-</span><span class="mi">1</span><span class="p">)</span>   <span class="c1"># Counts from 50 down to 40</span></pre>  

<h4>Note:</h4>
<p class="last">For <code class="docutils literal notranslate"><span class="pre">range()</span></code>, the start and step values are OPTIONAL.</p>

<h2>6.3.3. Try It!<a class="headerlink" href="#try-it" title="Permalink to this headline">¶</a></h2>  

<p>In the editor below, change the values inside of <code>range</code> to accomplish the following:</p>  

<ol>
<li>Print the numbers 0 - 5.</li>
<li>Print the numbers 33 - 45, including 45.</li>
<li>Print only the <strong>odd</strong> numbers from 0 - 20.</li>
<li>Print the numbers 25, 35, 45…95.</li>
<li>Print the numbers from -3 to -10.</li>
<li>Print by 3’s from 15 to -21.</li> </ol>  

```python.run  

# Change the start, stop, and step values in range to solve tasks 1 - 6 in the text.
# Tip: Use the 'clear' button in the console to remove old outputs.

for num in range(8):
  print(num)
```

<h2>6.3.4. Use Variables in <code class="docutils literal notranslate"><span class="pre">range</span></code><a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/range-options.html#use-variables-in-range" title="Permalink to this headline">¶</a></h2>
<p>To make a <code class="docutils literal notranslate"><span class="pre">for</span></code> loop run, we must tell Python exactly how many times we want
the loop body to repeat. However, sometimes this number changes each time the
program runs. Variables to the rescue!</p>
<h4>Tip:</h4>
<p class="last">Whenever possible, use <strong>variables</strong> instead of specific numbers inside
<code class="docutils literal notranslate"><span class="pre">range()</span></code>.</p>

<p>Paste these statements into the editor above (before the loop), and use the
variable names in <code class="docutils literal notranslate"><span class="pre">range</span></code>:</p>


<pre><span></span><span class="n">start_value</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">"Enter the FIRST number to print: "</span><span class="p">))</span>
<span class="n">end_value</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">"Enter the LAST number to print: "</span><span class="p">))</span>
<span class="n">step_value</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">"Enter the step value for the loop: "</span><span class="p">))</span>
</pre>

<p>Repeat each of the items in the <a class="reference internal" href="#range-tryit"><span class="std std-ref">Try It</span></a> section above. Enter the start, stop, and step values to print the
desired output.</p>
<h4>Warning:</h4>
<p class="last">A common mistake for new coders is to forget that the end value in
<code class="docutils literal notranslate"><span class="pre">range</span></code> is NOT assigned to the loop variable at any time.</p>


<p>After you pasted in the <code class="docutils literal notranslate"><span class="pre">input</span></code> statements and ran the program, did you have
to type <code class="docutils literal notranslate"><span class="pre">0,</span> <span class="pre">6,</span> <span class="pre">1</span></code> to get the numbers 0 - 5 to show in the console? The
<code class="docutils literal notranslate"><span class="pre">input</span></code> statement implies that we want our typed end value to show up, but
using the variable in <code class="docutils literal notranslate"><span class="pre">range</span></code> skips that number.</p>
<p>How do we fix this?</p>

<h2>6.3.5. Use Expressions in <code class="docutils literal notranslate"><span class="pre">range</span></code><a class="headerlink" href="#https://education.launchcode.org/lchs/chapters/loops/range-options.html#use-expressions-in-range" title="Permalink to this headline">¶</a></h2>
<p>Not only can we use variables inside <code class="docutils literal notranslate"><span class="pre">range</span></code>, we can also use <strong>expressions</strong>,
which we practiced in the <a class="reference internal" href="../data-and-variables/expressions-and-statements.html#expressions"><span class="std std-ref">Data and Variables</span></a> chapter.</p>
<p>For the program above, replace the <code class="docutils literal notranslate"><span class="pre">for</span></code> statement with this:</p>

<pre><span></span><span class="k">for</span> <span class="n">num</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">start_value</span><span class="p">,</span> <span class="n">end_value</span><span class="o">+</span><span class="mi">1</span><span class="p">,</span> <span class="n">step_value</span><span class="p">):</span>
</pre>

<p>For tasks 1 - 4, the expression <code class="docutils literal notranslate"><span class="pre">end_value</span> <span class="pre">+</span> <span class="pre">1</span></code> makes sure that the value we
type will be included in the loop. With the negative stop values in tasks 5 and
6, we need to use <code class="docutils literal notranslate"><span class="pre">end_value</span> <span class="pre">-</span> <span class="pre">1</span></code>.</p>
<h4>Try It:</h4>
<p>Run the following program. Enter different words to see how the behavior
changes.</p>

```python.run
word = "Python"

for num in range(len(word)):
  print(word*num)
```
<p class="last">When Python executes the <code class="docutils literal notranslate"><span class="pre">for</span></code> statement, the expression <code class="docutils literal notranslate"><span class="pre">len(word)</span></code>
returns the length of the string. So if <code class="docutils literal notranslate"><span class="pre">word</span> <span class="pre">=</span> <span class="pre">"Hi"</span></code>, then
<code class="docutils literal notranslate"><span class="pre">range(len(word))</span></code> acts just like <code class="docutils literal notranslate"><span class="pre">range(2)</span></code>.</p>


<h2>6.3.6. Check Your Understanding<a class="headerlink" href="#https://education.launchcode.org/lchs/chapters/loops/range-options.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
<p>[Click Here](https://education.launchcode.org/lchs/chapters/loops/range-options.html#check-your-understanding) to CYU</p>