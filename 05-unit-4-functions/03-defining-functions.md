<span class="section" id="defining-our-own-functions">
<h1><span class="section-number">10.3. </span>Defining Our Own Functions<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/functions/creating-functions.html#defining-our-own-functions" title="Permalink to this headline">¶</a></h1>
<p>Built-in functions in Python give us a lot of capabilities. Indeed, we gain even more coding potential by
writing our own functions.</p>
<p id="index-0">We’ll start by looking at the general syntax.</p>
<span class="section" id="function-syntax">
<span id="id1"></span><h2><span class="section-number">10.3.1. </span>Function Syntax<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/functions/creating-functions.html#function-syntax" title="Permalink to this headline">¶</a></h2>
<p>To create a function, use the following syntax:</p>
<span class="highlight-Python notranslate"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenodiv"><pre>1
2</pre></span></td><td class="code"><span class="highlight"><pre><span></span><span class="k">def</span> <span class="nf">function_name</span><span class="p">(</span> <span class="n">parameters</span> <span class="p">):</span>
   <span class="c1"># Code statements...</span>
</pre></span>
</td></tr></tbody></table></span>
<p id="index-1"><code class="docutils literal notranslate"><span class="pre">def</span></code> is a keyword that instructs Python to create a new function.</p>
<p id="index-2">Following <code class="docutils literal notranslate"><span class="pre">def</span></code> is the <strong>function name</strong>, which is the label that Python
attaches to the code. When writing our own functions, the programmer chooses the function name. Like any
other variable, a function name should describe the purpose of the function. The stronger we make the name,
the less confusion we add to our code. A list of good naming practices appears
in the next section.</p>
<span class="target" id="index-3"></span><p id="index-4">Following the function name, we define <strong>parameters</strong> within the parentheses.
Parameters are variables that can only be used within the function itself. We
can define a function with one parameter, multiple parameters, or no parameters
at all.</p>
<p>The number and names of the parameters depends on what we want the function to
do. Parameters specify what information, if any, the function needs in order to
do its job.</p>
<p>The <code class="docutils literal notranslate"><span class="pre">def</span></code> statement ends with a colon.</p>
<span class="section" id="naming-functions">
<span id="function-naming-rules"></span><h3><span class="section-number">10.3.1.1. </span>Naming Functions<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/functions/creating-functions.html#naming-functions" title="Permalink to this headline">¶</a></h3>
<p>Python function names should follow these rules:</p>
<ol class="arabic">
<li><p class="first">Names CANNOT match any Python keyword like <code class="docutils literal notranslate"><span class="pre">print</span></code> or <code class="docutils literal notranslate"><span class="pre">for</span></code>.</p>
<span class="admonition-tip admonition">
<p class="first admonition-title"><i class="fas fa-lightbulb" aria-hidden="true"></i>Tip</p>
<blockquote>Most code editors use syntax highlighting to indicate keywords. Paying
attention to the highlighting helps avoid this naming mistake.</blockquote>
</span>
</li>
<li><p class="first">Names use only lowercase letters.</p>
</li>
<li><p class="first">The name should describe exactly what the function does.</p>
<span class="admonition-tip admonition">
<p class="first admonition-title"><i class="fas fa-lightbulb" aria-hidden="true"></i>Tip</p>
<blockquote>You should prefer <i>long, descriptive names</i> over <i>short, abbreviated names</i>.
If someone unfamiliar with your code can read the function name and tell
you what it does, then you chose a good name.</blockquote>
</span>
</li>
<li><p class="first">For names with multiple words, separate the words with underscores (e.g.
<code class="docutils literal notranslate"><span class="pre">convert_score_to_percentage</span></code>).</p>
</li>
</ol>
<span class="admonition-examples admonition">
<h2>Examples</h2>
<p><strong>Good</strong></p>
<ul class="simple">
<li><code class="docutils literal notranslate"><span class="pre">convert_feet_to_meters</span></code></li>
<li><code class="docutils literal notranslate"><span class="pre">is_valid_number_entry</span></code></li>
<li><code class="docutils literal notranslate"><span class="pre">draw_square</span></code></li>
</ul>
<p><strong>Not Good</strong></p>
<ul class="last simple">
<li><code class="docutils literal notranslate"><span class="pre">convert</span></code></li>
<li><code class="docutils literal notranslate"><span class="pre">is_valid</span></code></li>
<li><code class="docutils literal notranslate"><span class="pre">draw</span></code></li>
</ul>
</span>
</span>
</span>
<span class="section" id="function-code">
<h2><span class="section-number">10.3.2. </span>Function Code<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/functions/creating-functions.html#function-code" title="Permalink to this headline">¶</a></h2>
<p id="index-5">After the <code class="docutils literal notranslate"><span class="pre">def</span></code> statement comes the <strong>function body</strong>. This is where we code
the action that the function carries out. The function body can contain any
amount of code (statements, loops, conditionals, etc.), but the lines must be
indented when compared to the <code class="docutils literal notranslate"><span class="pre">def</span></code> keyword. Python recognizes the end of the
function body once it finds the first <i>unindented</i> line after the <code class="docutils literal notranslate"><span class="pre">def</span></code>
keyword.</p>
<span class="admonition-example admonition">
<h4>Example</h4>
<span class="highlight-Python notranslate"><table class="highlighttable"><tbody><tr><td class="code"><span class="highlight"><pre><span></span><span class="k">def</span> <span class="nf">add_list_numbers</span><span class="p">(</span><span class="n">list_name</span><span class="p">):</span>
   <span class="n">total</span> <span class="o">=</span> <span class="mi">0</span>
   <span class="k">for</span> <span class="n">number</span> <span class="ow">in</span> <span class="n">list_name</span><span class="p">:</span>
      <span class="n">total</span> <span class="o">+=</span> <span class="n">number</span>
   <span class="k">return</span> <span class="n">total</span>
<span class="nb">print</span><span class="p">(</span><span class="s2">"Hello, World!"</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<p class="last">Line 1 defines the function name and parameter. Lines 2 - 6 are part of the
function body. Line 8 is even with the <code class="docutils literal notranslate"><span class="pre">def</span></code> keyword, so it is NOT part of
the <code class="docutils literal notranslate"><span class="pre">add_list_numbers</span></code> function.</p>
</span>
</span>
<span class="section" id="try-it">
<h2><span class="section-number">10.3.3. </span>Try It!<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/functions/creating-functions.html#try-it" title="Permalink to this headline">¶</a></h2>
<p>Let’s see function syntax in action. We first consider a loop that prints a
list of names.</p>
<span class="highlight-Python notranslate"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenodiv"></span></td><td class="code"><span class="highlight"><pre><span></span><span class="n">names</span> <span class="o">=</span> <span class="p">[</span><span class="s2">"Lena"</span><span class="p">,</span> <span class="s2">"James"</span><span class="p">,</span> <span class="s2">"Julio"</span><span class="p">]</span>
<span class="n">other_names</span> <span class="o">=</span> <span class="p">[</span><span class="s2">"Devon"</span><span class="p">,</span> <span class="s2">"Colin"</span><span class="p">,</span> <span class="s2">"Nalini Nadkarni"</span><span class="p">]</span>
<span class="k">for</span> <span class="n">name</span> <span class="ow">in</span> <span class="n">names</span><span class="p">:</span>
   <span class="nb">print</span><span class="p">(</span><span class="n">name</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<p>As written, this loop only prints out the names from the first list. Let’s
create a function that prints out the items from <i>any</i> list of names.</p>
<span class="admonition-example admonition">
<h4>Example</h4>
<p>Follow these steps to code your first function:</p>
<ol class="arabic">
<li><p class="first">On line 2, use the <code class="docutils literal notranslate"><span class="pre">def</span></code> keyword to set the name of the function and
the name of the parameter. Don’t forget to end the line with a colon.</p>
<p><code class="docutils literal notranslate"><span class="pre">def</span> <span class="pre">print_names(names_list):</span></code></p>
</li>
<li><p class="first">On lines 3 and 4, use a <code class="docutils literal notranslate"><span class="pre">for</span></code> loop to print each name from
<code class="docutils literal notranslate"><span class="pre">names_list</span></code>. Don’t forget to indent the lines compared to the <code class="docutils literal notranslate"><span class="pre">def</span></code>
statement!</p>
<span class="highlight-Python notranslate"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenodiv"><pre>3
4</pre></span></td><td class="code"><span class="highlight"><pre><span></span><span class="k">for</span> <span class="n">name</span> <span class="ow">in</span> <span class="n">names_list</span><span class="p">:</span>
   <span class="nb">print</span><span class="p">(</span><span class="n">name</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
</li>
<li><p class="first">Click <i>Run</i> to make sure your code contains no syntax errors. If it
does, debug the code before moving on.</p>
</li>
<li><p class="first">The program will not actually print anything to the console yet, but we
will fix that in a moment!</p>
</li>
</ol>
</span>
```python.run
# Code your function here:


names = ["Lena", "James", "Julio"]
other_names = ["Devon", "Colin", "Nalini Nadkarni"]

# Call your function once for each list of names:

```
<p>We can now use <code class="docutils literal notranslate"><span class="pre">print_names</span></code> just like the built-in Python functions. To
<i>call</i> our function, we need to type its name and include a list as the
argument.</p>
<p>In the editor above, call our new function twice by adding these
lines below the function body:</p>
<span class="highlight-Python notranslate"><span class="highlight"><pre><span></span><span class="n">print_names</span><span class="p">(</span><span class="n">names</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="s1">'------'</span><span class="p">)</span>
<span class="n">print_names</span><span class="p">(</span><span class="n">other_names</span><span class="p">)</span>
</pre></span>
</span>
<p>Run the code and examine the output. By calling the function with different
arguments (<code class="docutils literal notranslate"><span class="pre">names</span></code> and <code class="docutils literal notranslate"><span class="pre">other_names</span></code>), we use the same loop to print the
elements of each list to the console.</p>
<span class="admonition-note admonition">
<h4>Note</h4>
<p>There is nothing about our function that forces <code class="docutils literal notranslate"><span class="pre">names_list</span></code> to actually
contain names, or even strings. The function will work the same for ANY
list it is given. (TRY IT!)</p>
<p class="last">Therefore, a better name for this function would be <code class="docutils literal notranslate"><span class="pre">print_list_items</span></code>!</p>
</span>
</span>
<span class="section" id="defining-vs-calling">
<h2><span class="section-number">10.3.4. </span>Defining vs. Calling<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/functions/creating-functions.html#defining-vs-calling" title="Permalink to this headline">¶</a></h2>
<p>When we <i>define</i> a function, we make it available for later use. However, a
function does NOT run when it is defined. It must be <i>called</i> in order to
execute.</p>
<span class="admonition-warning admonition">
<h4>Warning</h4>
<p class="last">This is not only a common point of confusion for new programmers, but it can
also cause logic errors!</p>
</span>
<p>Let’s look at another example to see how this works.</p>
<span class="admonition-try-it admonition">
<h4>Try It!</h4>
<p>What happens if we define a function without calling it?</p>
<p>Run the following code as-is (the code contains no bugs). What gets printed?</p>
```python.run
# What happens if we define a function but don't call it?
def say_hello():
  print("Hello, World!")


```
<ol class="last arabic simple">
<li>In order for a function to run, it must be <i>called</i> by using its name.
Add the code <code class="docutils literal notranslate"><span class="pre">say_hello()</span></code> in line 5 and run the program again.</li>
<li>Does it matter if the <code class="docutils literal notranslate"><span class="pre">say_hello()</span></code> statement is indented relative to
the <code class="docutils literal notranslate"><span class="pre">def</span></code> statement?  Try changing the indentation to check!</li>
<li>Does it matter if we include parentheses in line 5? Try using
<code class="docutils literal notranslate"><span class="pre">say_hello</span></code> instead of <code class="docutils literal notranslate"><span class="pre">say_hello()</span></code>.</li>
</ol>
</span>
</span>
<span class="section" id="check-your-understanding">
<h2><span class="section-number">10.3.5. </span>Check Your Understanding<a class="headerlink" href="#check-your-understanding" title="https://education.launchcode.org/lchs/chapters/functions/creating-functions.html#check-your-understanding">¶</a></h2>
<span class="admonition-question admonition">
Go the [the textbook](https://education.launchcode.org/lchs/chapters/functions/creating-functions.html#check-your-understanding) to CYU

</span>
</span>

