<span class="section" id="list-basics">
<h1>8.1. List Basics<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/list-basics.html#list-basics" title="Permalink to this headline">¶</a></h1>
<p id="index-0">The Python <strong>list</strong> data type is another example of an <strong>ordered collection</strong>.
Lists store data values, which are called <strong>elements</strong>. Just like with strings, each
element has its own index value. However, strings are ordered collections of <strong>characters</strong> and the elements of lists can be of any data type.</p>
<span class="figure" id="id1">
![A label, languages, pointing to an array that contains &quot;Python&quot; at index 0, &quot;C#&quot; at index 1, &quot;Java&quot; at index 2, and &quot;JavaScript&quot; at index 3.](https://education.launchcode.org/lchs/_images/list-diagram.png)

<p class="caption"><span class="caption-text">This list contains four strings, and each value has its own index position.</span></p>
</span>
<span class="section" id="create-a-new-list">
<h2>8.1.1. Create a New List<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/list-basics.html#create-a-new-list" title="Permalink to this headline">¶</a></h2>
<p>There are several ways to create a new list. The simplest is to enclose the
elements in square brackets <code class="docutils literal notranslate"><span class="pre">[]</span></code>, with each element separated from the others
by commas.</p>
<span class="admonition-example admonition alert alert-info">
<h4>Example:</h4>
<span class="last highlight-Python notranslate"><table class="highlighttable"><tbody><tr><td class="linenos"><span class="linenospan"><pre>1
2
3
4</pre></span></td><td class="code"><span class="highlight"><pre><span></span><span class="n">numbers</span> <span class="o">=</span> <span class="p">[</span><span class="mi">5</span><span class="p">,</span> <span class="mi">15</span><span class="p">,</span> <span class="mi">15</span><span class="p">,</span> <span class="mi">0</span><span class="p">,</span> <span class="mi">25</span><span class="p">]</span>
<span class="n">strings</span> <span class="o">=</span> <span class="p">[</span><span class="s1">'banana'</span><span class="p">,</span> <span class="s1">'broccoli'</span><span class="p">,</span> <span class="s1">'kale'</span><span class="p">,</span> <span class="s1">'applesauce'</span><span class="p">]</span>
<span class="n">mixed_data</span> <span class="o">=</span> <span class="p">[</span><span class="s2">"Hello"</span><span class="p">,</span> <span class="mi">42</span><span class="p">,</span> <span class="kc">True</span><span class="p">,</span> <span class="mf">3.14</span><span class="p">,</span> <span class="p">[</span><span class="o">-</span><span class="mi">3</span><span class="p">,</span> <span class="mf">48.5</span><span class="p">]]</span>
<span class="n">empty_list</span> <span class="o">=</span> <span class="p">[]</span>
</pre></span>
</td></tr></tbody></table></span>
</span>
<ol class="arabic simple" id="index-1">
<li>Line 1 assigns a list of five integers to the variable <code class="docutils literal notranslate"><span class="pre">numbers</span></code>.</li>
<li>Line 2 assigns a list of four strings.</li>
<li>The elements of a list don’t have to be the same data type! The list in line
3 contains a string, an integer, a boolean, a float, and another list.</li>
<li>Line 4 assigns a special list that contains no elements, called the
<strong>empty list</strong>.</li>
</ol>
<span class="admonition-note admonition alert alert-info">
<h4>Note: </h4>
<p class="last">A list within another list is said to be <strong>nested</strong>. We will explore this idea
later in the chapter.</p>
</span>
</span>
<span class="section" id="accessing-elements">
<h2>8.1.2. Accessing Elements<a class="headerlink" href="#accessing-elements" title="Permalink to this headline">¶</a></h2>
<p>With strings, we accessed inspanidual characters by using square brackets. With lists, we use square brackets to access list elements. The
integer or expression inside the brackets gives the <strong>index</strong> for the element we
want.</p>
<blockquote>
<span>Remember that index values start at 0.</span></blockquote>
<p>Any integer (or an expression that returns a whole number) can be used as the
index. Negative index values identify elements from right-to-left, beginning
at <code class="docutils literal notranslate"><span class="pre">-1</span></code> for the last element in the list.</p>
<span class="admonition-try-it admonition alert alert-info">
<h4>Try It!</h4>
<p>Use index values to print out different elements from a list.</p>
<ol class="arabic simple">
<li>Add at least three new elements to <code class="docutils literal notranslate"><span class="pre">my_list</span></code>. Feel free to use values
of the same data type or different data types.</li>
<li>Note that line 4 prints the entire list (with brackets) to the console.</li>
<li>Change the index value in line 5 to print different elements from
<code class="docutils literal notranslate"><span class="pre">my_list</span></code>. Be sure to try both positive and negative integers.</li>
<li>Try using an expression (like <code class="docutils literal notranslate"><span class="pre">len(my_list)</span> <span class="pre">-</span> <span class="pre">2</span></code>) inside the brackets
in line 5.</li>
<li>What happens if you use an index value larger than the number of elements
in the list?</li>
</ol>

```python.run
# Practice adding new elements to the list, and use bracket notation to print single elements from the list.
my_list = ["Python"]

print(my_list)
print(my_list[0])
```
</span>
</span>
<span class="section" id="check-your-understanding">
<h2>8.1.3. Check Your Understanding<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/list-basics.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
Go to [the textbook](https://education.launchcode.org/lchs/chapters/lists/list-basics.html#check-your-understanding) to CYU.
</span>
</span>


