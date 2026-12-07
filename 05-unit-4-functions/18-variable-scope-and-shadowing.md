<span class="section" id="parameters-and-variables">
<h1><span class="section-number">10.8. </span>Parameters and Variables<a class="headerlink" href="#parameters-and-variables" title="Permalink to this headline">¶</a></h1>
<p>Earlier, we said that a parameter “behaves like a variable within the
function.” While this is true, the relationship between variables and
parameters is a bit more complicated.</p>
<span class="section" id="function-scope">
<span id="id1"></span><h2><span class="section-number">10.8.1. </span>Function Scope<a class="headerlink" href="#function-scope" title="Permalink to this headline">¶</a></h2>
<span class="target" id="index-0"></span><p id="index-1">The <strong>scope</strong> of a variable refers to where that variable is useable within a
program. Scope consists of all locations in a program where a variable can be
used or modified.</p>
<span class="admonition-warning admonition alert alert-info">
<h4>Warning</h4>
<p>A variable defined inside a function is NOT usable outside of that
function.</p>
</span>
<p>Consider the following function, which takes a string as a parameter and
returns a new string without hyphens, <code class="docutils literal notranslate"><span class="pre">-</span></code>.</p>
<span class="admonition-try-it admonition alert alert-info">
<h4>Try it!</h4>
<ol class="arabic">
<li><p>Run the program as-is, and examine the output.</p></li>
<li><p>On line 3, add the following code to the function body. Re-run the
program and examine the output.</p>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenodiv"><pre>3</pre></span></td><td class="code"><span class="highlight"><pre><span></span>   <span class="nb">print</span><span class="p">(</span><span class="n">phone_number</span><span class="p">,</span> <span class="n">str_with_hyphens</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
</li>
<li><p>On line 9, add <code class="docutils literal notranslate"><span class="pre">print(without_hyphens)</span></code> and run the program one more
time. You should receive an error message.</p></li>
</ol>
```python.run
def remove_hyphens(str_with_hyphens):
  without_hyphens = str_with_hyphens.replace('-', '')

  return without_hyphens

phone_number = "555-555-5555"
no_hyph_number = remove_hyphens(phone_number)
print(no_hyph_number)

```
</span>
<p>In step 1, the function <code class="docutils literal notranslate"><span class="pre">remove_hyphens</span></code> behaves as expected. It takes the
argument <code class="docutils literal notranslate"><span class="pre">"555-555-5555"</span></code>, removes the <code class="docutils literal notranslate"><span class="pre">"-"</span></code> symbols, and returns the
result. Line 7 assigns that result to the variable <code class="docutils literal notranslate"><span class="pre">no_hyph_number</span></code>, and line
8 prints it to the console.</p>
<p>In step 2, the <code class="docutils literal notranslate"><span class="pre">print</span></code> statement on line 3 shows us that the value of
<code class="docutils literal notranslate"><span class="pre">phone_number</span></code> has been assigned to the parameter <code class="docutils literal notranslate"><span class="pre">str_with_hyphens</span></code>. Both
variables are <i>visible</i> inside the function.</p>
<span class="admonition-warning admonition alert alert-info">
<h4>Warning:</h4>
<p>Since the original variable and the parameter have the same values, you
might be tempted to just use <code class="docutils literal notranslate"><span class="pre">phone_number</span></code> in the function.</p>
<blockquote>
<span><p>DON’T!</p>
</span></blockquote>
<p>We will explain why later, but it is important that you recognize this
warning now.</p>
</span>
<p>In step 3, we receive an error message (<code class="docutils literal notranslate"><span class="pre">NameError:</span> <span class="pre">name</span> <span class="pre">'without_hyphens'</span> <span class="pre">is</span>
<span class="pre">not</span> <span class="pre">defined</span></code>) when we try to print <code class="docutils literal notranslate"><span class="pre">without_hyphens</span></code> on line 9.</p>
<p>Line 7 calls <code class="docutils literal notranslate"><span class="pre">remove_hyphens</span></code>, which returns <code class="docutils literal notranslate"><span class="pre">without_hyphens</span></code> with the
value <code class="docutils literal notranslate"><span class="pre">"5555555555"</span></code>. However, once the function finishes <i>ALL VARIABLES AND
PARAMETERS WITHIN THE FUNCTION ARE DESTROYED</i>.</p>
<p>This is why line 9 produces a <code class="docutils literal notranslate"><span class="pre">NameError</span></code>—there is no longer a variable
named <code class="docutils literal notranslate"><span class="pre">without_hyphens</span></code>.</p>
<p>This is what we mean when we refer to <strong>scope</strong>. A variable is not always
usable throughout an entire program. Where it can be used depends on where it
is defined.</p>
<blockquote>
<span><p>Parameters and variables defined inside a function are only visible within
that function.</p>
</span></blockquote>
</span>
<span class="section" id="variable-shadowing">
<h2><span class="section-number">10.8.2. </span>Variable Shadowing<a class="headerlink" href="#variable-shadowing" title="Permalink to this headline">¶</a></h2>
<p>What about variables defined OUTSIDE of a function? We saw above that
<code class="docutils literal notranslate"><span class="pre">phone_number</span></code> was visible inside of the <code class="docutils literal notranslate"><span class="pre">remove_hyphens</span></code> function.</p>
<p>This situation is more complicated. A variable defined outside a
function <i>may</i> be visible within the function, but using it or trying to
change its value creates problems.</p>
<span class="admonition-try-it admonition alert alert-info">
<h4>Try it!</h4>
<p>Let’s take another look at our <code class="docutils literal notranslate"><span class="pre">remove_hyphens</span></code> function.</p>
<ol class="arabic">
<li><p>Run the program as-is, and examine the output.</p></li>
<li><p>On line 3, add the following code to the function body. Re-run the
program and examine the output.</p>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenodiv"><pre>3</pre></span></td><td class="code"><span class="highlight"><pre><span></span>   <span class="n">phone_number</span> <span class="o">=</span> <span class="s1">'1234'</span>
</pre></span>
</td></tr></tbody></table></span>
</li>
</ol>
```python.run
def remove_hyphens(str_with_hyphens):
  without_hyphens = str_with_hyphens.replace('-', '')

  print(phone_number)
  return without_hyphens

phone_number = "555-555-5555"
no_hyph_number = remove_hyphens(phone_number)
print(no_hyph_number)
print(phone_number)

```
</span>
<p>In step 1, even though <code class="docutils literal notranslate"><span class="pre">phone_number</span></code> is defined outside the function, it is
still visible within the function. When <code class="docutils literal notranslate"><span class="pre">remove_hyphens</span></code> is called and
<code class="docutils literal notranslate"><span class="pre">print(phone_number)</span></code> on line 4 runs, <code class="docutils literal notranslate"><span class="pre">phone_number</span></code> has the value
<code class="docutils literal notranslate"><span class="pre">"555-555-5555"</span></code>. This means that the scope of <code class="docutils literal notranslate"><span class="pre">phone_number</span></code> extends into
the function <code class="docutils literal notranslate"><span class="pre">remove_hyphens</span></code>.</p>
<p>In step 2, we assign <code class="docutils literal notranslate"><span class="pre">phone_number</span></code> a value of <code class="docutils literal notranslate"><span class="pre">'1234'</span></code> in line 3. Now line
4 displays that new number in the console. However, line 10 still prints the
<i>original</i> value <code class="docutils literal notranslate"><span class="pre">555-555-5555</span></code>.</p>
<p>Line 3 actually defines a NEW <code class="docutils literal notranslate"><span class="pre">phone_number</span></code> variable inside the function,
and this variable is <i>different</i> from the one outside of the function. This
situation confuses many new coders—we created two variables that have the
same name but different values. Yuck!</p>
<span class="admonition-tip admonition alert alert-info">
<p class="admonition-title"><i class="fas fa-lightbulb" aria-hidden="true"></i>Tip</p>
<p>Do NOT define variables inside a function that use the same names found
outside of the function.</p>
</span>
<span class="admonition-example admonition alert alert-info">
<p class="admonition-title"><i class="fas fa-binoculars" aria-hidden="true"></i>Example</p>
<p>What if we did something like this:</p>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td>
<span><pre>
1
2
3
4
5
6
</pre></span>
</td><td class="code"><span class="highlight"><pre><span></span><span class="k">def</span> <span class="nf">remove_hyphens</span><span class="p">(</span><span class="n">phone_number</span><span class="p">)</span>
   <span class="n">without_hyphens</span> <span class="o">=</span> <span class="n">phone_number</span><span class="o">.</span><span class="n">replace</span><span class="p">(</span><span class="s1">'-'</span><span class="p">,</span> <span class="s1">''</span><span class="p">)</span>
   <span class="k">return</span> <span class="n">without_hyphens</span>
  <span>
  </span><span class="n">phone_number</span> <span class="o">=</span> <span class="s2">"614-555-5555"</span>
<span class="n">no_hyph_number</span> <span class="o">=</span> <span class="n">remove_hyphens</span><span class="p">(</span><span class="s1">'56-78'</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<p>We don’t recommend doing this! Are you having trouble interpreting this code?
When the function runs, does <code class="docutils literal notranslate"><span class="pre">phone_number</span></code> on line 2 have the value <code class="docutils literal notranslate"><span class="pre">"614-555-5555"</span></code> or
<code class="docutils literal notranslate"><span class="pre">'56-78'</span></code>? Feel free to run this code in the editor above to find out.</p>
</span>
<p id="index-2">An interesting thing happens when a function parameter has the same name as a
variable defined outside of that function.</p>
<p>While the variable <code class="docutils literal notranslate"><span class="pre">phone_number</span></code> declared on line 5 is visible inside
<code class="docutils literal notranslate"><span class="pre">remove_hyphens</span></code>, it is <i>hidden</i> by the function parameter with the same
name. When <code class="docutils literal notranslate"><span class="pre">remove_hyphens('56-78')</span></code> is called, and
<code class="docutils literal notranslate"><span class="pre">phone_number.replace('-',</span> <span class="pre">'')</span></code> runs, <code class="docutils literal notranslate"><span class="pre">phone_number</span></code> has the value
<code class="docutils literal notranslate"><span class="pre">'56-78'</span></code>, which is the argument passed into the function.</p>
<p>This situation is called <strong>shadowing</strong>. We can imagine that a function
parameter <i>casts a shadow</i> over a variable of the same name and hides it from
view.</p>
<h4>Warning</h4>
<p>There is NO good reason to allow variable shadowing in your programs!</p>
<p><i>Avoid giving variables and function parameters the same name.</i></p>
</span>
</span>