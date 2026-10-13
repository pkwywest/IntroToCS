
<h1>5.5. Conditionals</h1>
<p id="index-0">At the beginning of this chapter, we presented an example of an app that tracks
overdue library books.</p>
<h4>Example:</h4>
<p class="last">Consider an application that reminds you when you have an overdue book. The
app sends you a message <strong>only if</strong> the due date has passed and you have not returned the book.</p>

<p>The app sends a message to the user if the condition “the book is overdue” is true.</p>

<p>In Python and other programming languages, <strong>conditional statements</strong> are used
to either run or skip certain parts of the code. If a condition is <code >True</code>,
then the program runs a specific block of code. Otherwise, the program ignores
that code and performs a different action.</p>

<span id="if"></span><h2>5.5.1. <code>if</code> Statements</h2>
<p>The most basic form of a conditional is an <strong>if statement</strong>. Here’s how to create one in Python:</p>


<td class="code"><pre><span></span><span class="k">if</span> <span class="n">condition</span><span class="p">:</span>
   <span class="c1"># Code statement 1</span>
   <span class="c1"># Code statement 2</span>
   <span class="c1"># Code statement 3</span>
   <span class="c1"># etc.</span>
</pre>
<p><strong>Syntax Notes:</strong></p>
<ol class="arabic simple">
<li>The <code class="docutils literal notranslate"><span class="pre">if</span></code> statement consists of a header line and a body. The header line
begins with the keyword <code class="docutils literal notranslate"><span class="pre">if</span></code> followed by a condition and then a
colon (<code class="docutils literal notranslate"><span class="pre">:</span></code>).</li>
<li><code class="docutils literal notranslate"><span class="pre">condition</span></code> is a boolean expression, which returns either <code class="docutils literal notranslate"><span class="pre">True</span></code> or
<code class="docutils literal notranslate"><span class="pre">False</span></code>. Examples include <code class="docutils literal notranslate"><span class="pre">name</span> <span class="pre">==</span> <span class="pre">'Jack'</span></code> or <code class="docutils literal notranslate"><span class="pre">points</span> <span class="pre">&gt;</span> <span class="pre">10</span></code>.</li>
<li>The statements underneath the header make up a <strong>code block</strong> (lines
2 - 5). Note that these statements MUST be indented, and the code block
can be any size.</li>
<li>The indented code runs if the condition evaluates to <code class="docutils literal notranslate"><span class="pre">True</span></code>. If the
condition is <code class="docutils literal notranslate"><span class="pre">False</span></code>, this code gets ignored.</li>
<li><strong>The first *unindented* line marks the end of the if statement</strong>.</li>
</ol>
<p>Here is an example that checks the length of a string:</p>

<pre><span></span><span class="n">text</span> <span class="o">=</span> <span class="s2">"Don't Panic"</span>

if <span class="nb">len</span><span class="p">(</span><span class="n">text</span><span class="p">)</span> <span class="o">&gt;=</span> <span class="mi">10</span><span class="p">:</span>
   <span class="nb">print</span><span class="p">(</span><span class="n">text</span><span class="p">,</span> <span class="s2">"has more than 10 characters."</span><span class="p">)</span>
</pre>
<p><code class="docutils literal notranslate"><span class="pre">len(text)</span></code> returns the number of characters in the string stored in
<code class="docutils literal notranslate"><span class="pre">text</span></code>. If the comparison is <code class="docutils literal notranslate"><span class="pre">True</span></code>, then line 4 prints the message to the
console. If the string is less than 10 characters long, then no message
appears.</p>

<h4>Note:</h4>
<p>Should you indent with tabs or spaces? This question usually starts BIG
arguments within the programming world (think Marvel vs. DC or Hermione
Granger marrying Harry instead of Ron).</p>
<p>Many code editors automatically indent the lines within an <code class="docutils literal notranslate"><span class="pre">if</span></code> block, so most
of the time you won’t need to worry about how far to move in the cursor.
However, here are the accepted guidelines for Python:</p>
<ol class="last arabic simple">
<li>Use SPACES, not tabs</li>
<li>Four spaces are preferred</li>
<li>Indentation must be consistent within a code block.</li>
</ol>

<h3>5.5.1.1. Try It!</h3>
<p>In the editor below, try the following:</p>
<ol class="arabic simple">
<li>Run the code as-is.</li>
<li>Assign <code class="docutils literal notranslate"><span class="pre">num</span></code> a positive value, then re-run the code.</li>
<li>Indent line 6 to match line 4, then re-run the code. How did the output
change?</li>
<li>Change the condition to print a message when <code class="docutils literal notranslate"><span class="pre">num</span></code> is positive.</li>
<li><strong>Advanced:</strong> Use the <a class="reference internal" href="../data-and-variables/operators.html#modulo"><span class="std std-ref">modulus operator</span></a> (<code class="docutils literal notranslate"><span class="pre">%</span></code>) in line 3 in
order to print a message when <code class="docutils literal notranslate"><span class="pre">num</span></code> is even.</li>
</ol>
<iframe src="https://trinket.io/embed/python3/b4f511bb0e46" width="100%" height="200" frameborder="1" marginwidth="0" marginheight="0"></iframe>

<h2>5.5.2. <code>else</code> Clause</h2>
<p>The example above either prints a message or nothing at all, depending on the
value of <code class="docutils literal notranslate"><span class="pre">num</span></code>. What if we ALWAYS want to print something, but we want the
message to change based on the value of <code class="docutils literal notranslate"><span class="pre">num</span></code>?</p>
<p id="index-2">Adding an <strong>else clause</strong> to an <code class="docutils literal notranslate"><span class="pre">if</span></code> statement allows us to include code that
runs when the condition is <code class="docutils literal notranslate"><span class="pre">False</span></code>.</p>
<h4>Example: </h4>
<ol class="arabic simple">
<li>Run the following code as-is and examine the output.</li>
<li>Change line 2 to <code class="docutils literal notranslate"><span class="pre">book_status</span> <span class="pre">=</span> <span class="pre">'overdue'</span></code> and run the code again.</li>
<li>How does the output change?</li>
</ol>



```python.run
book_title = 'Ready Player One'
book_status = ''

if book_status == 'overdue':
  print(book_title + ' is overdue!')
else:
  print('No overdue books!')
```
<p>This structure is known as an <strong>if/else statement</strong>, and it allows our program to <strong>branch</strong>. The flow of the program takes one of two paths when it reaches a conditional, depending on whether the condition is <code class="docutils literal notranslate"><span class="pre">True</span></code> or <code class="docutils literal notranslate"><span class="pre">False</span></code>.</p>
![Control Flow Diagram](https://education.launchcode.org/lchs/_images/conditional-flow.png)
<h2>5.5.3. Check Your Understanding<a class="headerlink" href=https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/conditionals.html#check-your-understanding title="5.5.3 Check Your Understanding">¶</a></h2>
Click above to go to the LCHS Textbook to CYU
