<span class="section" id="the-reverse-string-function">
<h3>10.9.1.1. The <code class="docutils literal notranslate"><span class="pre">reverse_string</span></code> Function<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/functions/composing-functions.html#the-reverse-string-function" title="Permalink to this headline">¶</a></h3>
<p>Let’s write a function that, given a string, returns its reverse.</p>
<p>One approach is to use the list method <code class="docutils literal notranslate"><span class="pre">reverse()</span></code> in combination with
<code class="docutils literal notranslate"><span class="pre">list()</span></code> and <code class="docutils literal notranslate"><span class="pre">join()</span></code> (this was covered in the
<a class="reference internal" href="../lists/split-and-join.html#list-reverse-a-string"><span class="std std-ref">split and join section</span></a>).</p>
<span class="highlight-python notranslate" id="reverse-func"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenodiv"><pre>1
2
3
4</pre></span></td><td class="code"><span class="highlight"><pre><span></span><span class="k">def</span> <span class="nf">reverse_string</span><span class="p">(</span><span class="n">a_string</span><span class="p">):</span>
   <span class="n">letters_list</span> <span class="o">=</span> <span class="nb">list</span><span class="p">(</span><span class="n">a_string</span><span class="p">)</span>
   <span class="n">letters_list</span><span class="o">.</span><span class="n">reverse</span><span class="p">()</span>
   <span class="k">return</span> <span class="s1">''</span><span class="o">.</span><span class="n">join</span><span class="p">(</span><span class="n">letters_list</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<p>Let’s break down the steps carried out by this function:</p>
<ol class="arabic simple">
<li><strong>Turn the string into a list of characters.</strong> We call <code class="docutils literal notranslate"><span class="pre">list(a_string)</span></code>,
which returns a list of the individual characters that make up the string.</li>
<li><strong>Reverse the list of characters.</strong> To do this, we use the built-in list
method <code class="docutils literal notranslate"><span class="pre">reverse()</span></code>.</li>
<li><strong>Join the reversed character list into a string.</strong> We call
<code class="docutils literal notranslate"><span class="pre">''.join(letters_list)</span></code>. Joining with the empty string combines all of the
list elements together into a single string with no spaces in between.</li>
</ol>
</span>

<h4>Note: </h4>
<p>This is <i>one</i> way of reversing the characters in a string. There are many other ways to do it (try using a <code>for</code> loop and the accumulator pattern).</p>

<span class="section" id="the-is-palindrome-function">
<span id="palindrome-function"></span><h3>10.9.1.2. The <code class="docutils literal notranslate"><span class="pre">is_palindrome</span></code> Function<a class="headerlink" href="#the-is-palindrome-function" title="Permalink to this headline">¶</a></h3>
<p>Using our <code class="docutils literal notranslate"><span class="pre">reverse_string</span></code> function, we can now create our palindrome
checker. Our approach will be to take the string argument, reverse it, and then compare the reversed string to the original.</p>

```python.run
runnable code goes here
```

<p>Here are a few strings to try:</p>
<ol class="arabic simple">
<li><code class="docutils literal notranslate"><span class="pre">'dad'</span></code>      (True)</li>
<li><code class="docutils literal notranslate"><span class="pre">'Mom'</span></code>      (False)</li>
<li><code class="docutils literal notranslate"><span class="pre">'radar'</span></code>    (True)</li>
<li><code class="docutils literal notranslate"><span class="pre">'taco</span> <span class="pre">cat'</span></code> (False)</li>
</ol>
<h4>Try It!</h4>
<p>Currently, the code does not count <code class="docutils literal notranslate"><span class="pre">'Mom'</span></code> as a palindrome because
<code class="docutils literal notranslate"><span class="pre">'Mom'</span></code> is not the same string as <code class="docutils literal notranslate"><span class="pre">'moM'</span></code>. Try making the
<code class="docutils literal notranslate"><span class="pre">is_palindrome</span></code> function <i>case-insensitive</i> by using the <code class="docutils literal notranslate"><span class="pre">.lower()</span></code>
string method.</p>
<p class="last">Case-insensitive means that both <code class="docutils literal notranslate"><span class="pre">mom</span></code> and <code class="docutils literal notranslate"><span class="pre">Mom</span></code> return <code class="docutils literal notranslate"><span class="pre">True</span></code> for
being palindromes.</p>
</span>


