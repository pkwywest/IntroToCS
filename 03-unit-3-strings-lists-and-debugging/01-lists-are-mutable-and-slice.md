<span class="section" id="working-with-lists">
<h1>8.3. Working with Lists<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#working-with-lists"  title="Permalink to this headline">¶</a></h1>
<p id="index-0">Unlike strings, lists are <strong>mutable</strong>. This means we can change the values of
the elements inside the list, add new elements to the list, remove items from
the list, or change the order of the elements.</p>
<span class="section" id="changing-one-element">
<h2>8.3.1. Changing One Element<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#changing-one-element"  title="Permalink to this headline">¶</a></h2>
<p>To update a single item in a list, use the syntax:</p>
<span class="highlight-python notranslate"><span class="highlight"><pre><span></span><span class="n">list_name</span><span class="p">[</span><span class="n">index</span><span class="p">]</span> <span class="o">=</span> <span class="n">new_value</span>
</pre></span>
</span>
<p><code class="docutils literal notranslate"><span class="pre">list_name[index]</span></code> identifies the element in the list that we want to change.
The <code class="docutils literal notranslate"><span class="pre">=</span></code> operator assigns <code class="docutils literal notranslate"><span class="pre">new_value</span></code> to that index location.</p>
<h4>Example</h4>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="code"><span class="highlight"><pre><span></span><span class="n">grocery_list</span> <span class="o">=</span> <span class="p">[</span><span class="s2">"granola bars"</span><span class="p">,</span> <span class="s2">"veggies"</span><span class="p">,</span> <span class="s2">"TP"</span><span class="p">,</span> <span class="s2">"other healthy stuff"</span><span class="p">]</span>
<span class="nb">print</span><span class="p">(</span><span class="n">grocery_list</span><span class="p">)</span>

<span class="n">grocery_list</span><span class="p">[</span><span class="mi">0</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"pears"</span>        <span class="c1"># Set the value at index 0 to be "pears"</span>
<span class="n">grocery_list</span><span class="p">[</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span> <span class="o">=</span> <span class="s2">"chocolate"</span>   <span class="c1"># Set the value at index -1 to be "chocolate"</span>
<span class="nb">print</span><span class="p">(</span><span class="n">grocery_list</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<h4>Console Output: </h4>
<span class="last highlight-none notranslate"><span class="highlight"><pre><span></span>['granola bars', 'veggies', 'TP', 'other healthy stuff']
['pears', 'veggies', 'TP', 'chocolate']
</pre></span>
</span>
</span>
</span>
<span class="section" id="removing-elements-part-1">
<h2>8.3.2. Removing Elements (Part 1)<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#removing-elements-part-1" title="Permalink to this headline">¶</a></h2>
<p>To remove one or more elements from a list, we can use the <code class="docutils literal notranslate"><span class="pre">del</span></code> function.
Here, <code class="docutils literal notranslate"><span class="pre">del</span></code> stands for <strong>delete</strong>.</p>
<p>The general syntax is:</p>
<span class="highlight-python notranslate"><span class="highlight"><pre><span></span><span class="k">del</span> <span class="n">list_name</span><span class="p">[</span><span class="n">index</span><span class="p">]</span>       <span class="c1"># Removes the element at index.</span>
<span class="k">del</span> <span class="n">list_name</span><span class="p">[</span><span class="n">start</span><span class="p">:</span><span class="n">end</span><span class="p">]</span>   <span class="c1"># Removes the elements from the 'start' index up to but</span>
                           <span class="c1"># NOT including the 'end' index.</span>
</pre></span>
</span>
<p>Note that <code class="docutils literal notranslate"><span class="pre">del</span></code> does NOT use parentheses <code class="docutils literal notranslate"><span class="pre">()</span></code>.</p>
<span class="admonition-example admonition alert alert-info">
<h4>Example:</h4>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="code"><span class="highlight"><pre><span></span><span class="n">num_strings</span> <span class="o">=</span> <span class="p">[</span><span class="s1">'one'</span><span class="p">,</span> <span class="s1">'two'</span><span class="p">,</span> <span class="s1">'three'</span><span class="p">]</span>
<span class="k">del</span> <span class="n">num_strings</span><span class="p">[</span><span class="mi">1</span><span class="p">]</span>      <span class="c1"># Removes the element at index 1.</span>
<span class="nb">print</span><span class="p">(</span><span class="n">num_strings</span><span class="p">)</span>

<span class="n">letter_list</span> <span class="o">=</span> <span class="p">[</span><span class="s1">'a'</span><span class="p">,</span> <span class="s1">'b'</span><span class="p">,</span> <span class="s1">'c'</span><span class="p">,</span> <span class="s1">'x'</span><span class="p">,</span> <span class="s1">'y'</span><span class="p">,</span> <span class="s1">'z'</span><span class="p">]</span>
<span class="k">del</span> <span class="n">letter_list</span><span class="p">[</span><span class="mi">1</span><span class="p">:</span><span class="mi">5</span><span class="p">]</span>    <span class="c1"># Removes each element from index 1 - 4.</span>
<span class="nb">print</span><span class="p">(</span><span class="n">letter_list</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<h4>Console Output: </h4>
<span class="last highlight-none notranslate"><span class="highlight"><pre><span></span>['one', 'three']
['a', 'z']
</pre></span>
</span>
</span>
<p>There are multiple ways to add or remove elements from a list. We will examine
these below and on the <a class="reference internal" href="https://education.launchcode.org/lchs/chapters/lists/list-methods.html#list-methods"><span class="std std-ref">List Methods</span></a> page.</p>
</span>
<span class="section" id="the-slice-operator">
<h2>8.3.3. The Slice Operator<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#the-slice-operator" title="Permalink to this headline">¶</a></h2>
<p>Used on the <strong>right hand side</strong> of the <code class="docutils literal notranslate"><span class="pre">=</span></code> operator, a slice returns a smaller
portion of a list.</p>
<span class="highlight-none notranslate"><span class="highlight"><pre><span></span>new_list = old_list[start : end]
</pre></span>
</span>
<p>Used on the <strong>left hand side</strong> of the <code class="docutils literal notranslate"><span class="pre">=</span></code> operator, a slice will either
<strong>insert, replace, or remove</strong> elements.</p>
<p>The general syntax is:</p>
<span class="highlight-none notranslate"><span class="highlight"><pre><span></span>list_name[start : end] = [new values...]
</pre></span>
</span>
<p>Note that the new values must be inside brackets <code class="docutils literal notranslate"><span class="pre">[]</span></code> and separated from each
other by commas.</p>
<span class="section" id="inserting-new-elements">
<h3>8.3.3.1. Inserting New Elements<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#inserting-new-elements" title="Permalink to this headline">¶</a></h3>
<p>Make the <code class="docutils literal notranslate"><span class="pre">start</span></code> and <code class="docutils literal notranslate"><span class="pre">end</span></code> values the same. This inserts all of the new
values into the list, starting at the chosen index. Existing elements get
pushed to later positions in the list.</p>
<span class="admonition-example admonition alert alert-info">
<h4>Example:</h4>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="code"><span class="highlight"><pre><span></span><span class="n">my_list</span> <span class="o">=</span> <span class="p">[</span><span class="mi">3</span><span class="p">,</span> <span class="mi">6</span><span class="p">,</span> <span class="mi">9</span><span class="p">,</span> <span class="mi">12</span><span class="p">]</span>
<span class="nb">print</span><span class="p">(</span><span class="n">my_list</span><span class="p">)</span>

<span class="n">my_list</span><span class="p">[</span><span class="mi">2</span><span class="p">:</span><span class="mi">2</span><span class="p">]</span> <span class="o">=</span> <span class="p">[</span><span class="s1">'a'</span><span class="p">,</span> <span class="s1">'b'</span><span class="p">,</span> <span class="s1">'cde'</span><span class="p">]</span> <span class="c1"># Inserts 3 new elements starting at index 2.</span>
<span class="nb">print</span><span class="p">(</span><span class="n">my_list</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<p><strong>Console Output</strong></p>
<span class="last highlight-none notranslate"><span class="highlight"><pre><span></span>[3, 6, 9, 12]
[3, 6, 'a', 'b', 'cde', 9, 12]
</pre></span>
</span>
</span>
</span>
<span class="section" id="replacing-elements">
<h3>8.3.3.2. Replacing Elements<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#replacing-elements" title="Permalink to this headline">¶</a></h3>
<p>Make the <code class="docutils literal notranslate"><span class="pre">start</span></code> and <code class="docutils literal notranslate"><span class="pre">end</span></code> values different. The elements from index
<code class="docutils literal notranslate"><span class="pre">start</span></code> to <code class="docutils literal notranslate"><span class="pre">end</span></code> (NOT including <code class="docutils literal notranslate"><span class="pre">end</span></code>) get replaced with the new values.</p>
<p>Note that the number of old and new values can be different.</p>
<span class="admonition-example admonition alert alert-info">
<h4>Example:</h4>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="code"><span class="highlight"><pre><span></span><span class="n">my_list</span> <span class="o">=</span> <span class="p">[</span><span class="mi">10</span><span class="p">,</span> <span class="mi">20</span><span class="p">,</span> <span class="mi">30</span><span class="p">,</span> <span class="mi">40</span><span class="p">,</span> <span class="mi">50</span><span class="p">,</span> <span class="mi">60</span><span class="p">,</span> <span class="mi">70</span><span class="p">,</span> <span class="mi">80</span><span class="p">]</span>
<span class="nb">print</span><span class="p">(</span><span class="n">my_list</span><span class="p">)</span>

<span class="n">my_list</span><span class="p">[</span><span class="mi">1</span><span class="p">:</span><span class="mi">6</span><span class="p">]</span> <span class="o">=</span> <span class="p">[</span><span class="o">-</span><span class="mi">1</span><span class="p">,</span> <span class="o">-</span><span class="mi">3</span><span class="p">]</span> <span class="c1"># Replaces the elements from indexes 1 - 5 with two new values.</span>
<span class="nb">print</span><span class="p">(</span><span class="n">my_list</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<h4>Console Output:</h4>
<span class="last highlight-none notranslate"><span class="highlight"><pre><span></span>[10, 20, 30, 40, 50, 60, 70, 80]
[10, -1, -3, 70, 80]
</pre></span>
</span>
</span>
</span>
<span class="section" id="removing-elements-part-2">
<h3>8.3.3.3. Removing Elements (Part 2)<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#removing-elements-part-2" title="Permalink to this headline">¶</a></h3>
<p>The syntax is the same as above, but use the empty list instead of specific
values.</p>
<span class="admonition-example admonition alert alert-info">
<h4>Example:</h4>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="code"><span class="highlight"><pre><span></span><span class="n">my_list</span> <span class="o">=</span> <span class="p">[</span><span class="mi">10</span><span class="p">,</span> <span class="mi">20</span><span class="p">,</span> <span class="mi">30</span><span class="p">,</span> <span class="mi">40</span><span class="p">,</span> <span class="mi">50</span><span class="p">,</span> <span class="mi">60</span><span class="p">,</span> <span class="mi">70</span><span class="p">,</span> <span class="mi">80</span><span class="p">]</span>
<span class="nb">print</span><span class="p">(</span><span class="n">my_list</span><span class="p">)</span>

<span class="n">my_list</span><span class="p">[</span><span class="mi">1</span><span class="p">:</span><span class="mi">6</span><span class="p">]</span> <span class="o">=</span> <span class="p">[]</span> <span class="c1"># Removes the elements from indexes 1 - 5.</span>
<span class="nb">print</span><span class="p">(</span><span class="n">my_list</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<p><strong>Console Output</strong></p>
<span class="last highlight-none notranslate"><span class="highlight"><pre><span></span>[10, 20, 30, 40, 50, 60, 70, 80]
[10, 70, 80]
</pre></span>
</span>
</span>
</span>
</span>
<span class="section" id="try-it">
<h2>8.3.4. Try It!<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#try-it" title="Permalink to this headline">¶</a></h2>
<span class="admonition-example admonition alert alert-info">
<h4>Example:</h4>
<p>In the editor below:</p>
<ol class="arabic simple">
<li>Change a single value inside <code class="docutils literal notranslate"><span class="pre">conjunctions</span></code>.</li>
<li>Use <code class="docutils literal notranslate"><span class="pre">del</span></code> to remove a single value from <code class="docutils literal notranslate"><span class="pre">conjunctions</span></code>.</li>
<li>Use <code class="docutils literal notranslate"><span class="pre">del</span></code> to remove multiple values from <code class="docutils literal notranslate"><span class="pre">conjunctions</span></code>.</li>
<li>Practice using the slice operator to insert, remove, or replace one or
more elements from <code class="docutils literal notranslate"><span class="pre">conjunctions</span></code>.</li>
</ol>
```python.run
# Follow the listed steps (pun intended) to change one or more elements:
conjunctions = ['and', 'nor', 'yet', 'for', 'or', 'but', 'so']

```
</span>
</span>
<span class="section" id="check-your-understanding">
<h2>8.3.5. Check Your Understanding<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
Go to [the textbook](https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#check-your-understanding) to CYU
</span>

