<span class="section" id="string-methods">
<h1>7.5. String Methods<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/string-methods.html#string-methods" title="Permalink to this headline">¶</a></h1>
<p>The <code class="docutils literal notranslate"><span class="pre">str</span></code> data type includes a special group of operations, called <strong>methods</strong>,
that we can use to make routine tasks easier. A method performs a specific
action on the data within an object. For strings, the methods usually create a
new string from the characters of the original.</p>
<p>Python provides many useful methods for string objects.</p>
<span class="section" id="common-string-methods">
<h2>7.5.1. Common String Methods<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/string-methods.html#common-string-methods" title="Permalink to this headline">¶</a></h2>
<p id="index-0">Here we present the most commonly-used string methods. Clicking on the name of
any method leads to examples and a more detailed description.</p>
<table border="0" class="table table-striped" id="id1">

<thead valign="bottom">
<tr class="row-odd"><th class="head">Method</th>
<th class="head">Syntax</th>
<th class="head">Description</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><a class="reference internal" href="../../appendices/string-methods/count-examples.html#string-count-examples"><span class="std std-ref">count</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">string_name.count(search_string)</span></code></td>
<td>Returns the number of times <code class="docutils literal notranslate"><span class="pre">search_string</span></code> occurs in <code class="docutils literal notranslate"><span class="pre">string_name</span></code>.</td>
</tr>
<tr class="row-odd"><td><a class="reference internal" href="../../appendices/string-methods/find-index-examples.html#string-find-examples"><span class="std std-ref">find</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">string_name.find(a_string)</span></code></td>
<td>Returns the index of the first occurrence of <code class="docutils literal notranslate"><span class="pre">a_string</span></code> in
<code class="docutils literal notranslate"><span class="pre">string_name</span></code>. The method returns -1 if <code class="docutils literal notranslate"><span class="pre">a_string</span></code> is not found.</td>
</tr>
<tr class="row-even"><td><a class="reference internal" href="../../appendices/string-methods/find-index-examples.html#string-find-examples"><span class="std std-ref">index</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">string_name.index(a_string)</span></code></td>
<td>Returns the index of the first occurrence of <code class="docutils literal notranslate"><span class="pre">a_string</span></code> in
<code class="docutils literal notranslate"><span class="pre">string_name</span></code>. If <code class="docutils literal notranslate"><span class="pre">a_string</span></code> is not found, the method throws an
error.</td>
</tr>
<tr class="row-odd"><td><a class="reference internal" href="../../appendices/string-methods/lower-upper-examples.html#string-lower-examples"><span class="std std-ref">lower</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">string_name.lower()</span></code></td>
<td>Returns a copy of the given string, with all uppercase letters converted
to lowercase.</td>
</tr>
<tr class="row-even"><td><a class="reference internal" href="../../appendices/string-methods/replace-examples.html#string-replace-examples"><span class="std std-ref">replace</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">string_name.replace(a_string,</span> <span class="pre">replacement)</span></code></td>
<td>Returns a copy of <code class="docutils literal notranslate"><span class="pre">string_name</span></code> with every occurrence of <code class="docutils literal notranslate"><span class="pre">a_string</span></code>
replaced by the <code class="docutils literal notranslate"><span class="pre">replacement</span></code> string.</td>
</tr>
<tr class="row-odd"><td><a class="reference internal" href="../../appendices/string-methods/split-list-examples.html#string-split-examples"><span class="std std-ref">split and list</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">string_name.split('character')</span></code></td>
<td>Splits the string at each occurrence of <code class="docutils literal notranslate"><span class="pre">character</span></code>, and returns a
list of smaller strings.</td>
</tr>
<tr class="row-even"><td><a class="reference internal" href="../../appendices/string-methods/strip-examples.html#string-strip-examples"><span class="std std-ref">strip</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">string_name.strip('characters')</span></code></td>
<td>Returns a copy of the given string with leading and trailing
<code class="docutils literal notranslate"><span class="pre">characters</span></code> strings removed. By default, <code class="docutils literal notranslate"><span class="pre">characters</span></code> is a space.</td>
</tr>
<tr class="row-odd"><td><a class="reference internal" href="../../appendices/string-methods/lower-upper-examples.html#string-upper-examples"><span class="std std-ref">upper</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">string_name.upper()</span></code></td>
<td>Returns a copy of the given string, with all lowercase letters converted
to uppercase.</td>
</tr>
</tbody>
</table>
<p>You can find complete lists of the Python string methods on
<a class="reference external" href="https://www.w3schools.com/python/python_ref_string.asp" target="_blank">W3Schools<i class="fas fa-external-link-alt" aria-hidden="true"></i></a> and
<a class="reference external" href="https://docs.python.org/3/library/stdtypes.html?highlight=lower#string-methods" target="_blank">the official Python documentation site<i class="fas fa-external-link-alt" aria-hidden="true"></i></a>.</p>
<span class="admonition-tip admonition alert alert-info">
<h4>Tip:</h4>
<p>String methods can be combined in a process called <strong>method chaining</strong>.
Given <code class="docutils literal notranslate"><span class="pre">word</span> <span class="pre">=</span> <span class="pre">'Python'</span></code>:</p>
<ol class="arabic simple">
<li><code class="docutils literal notranslate"><span class="pre">word.upper()</span></code> returns <code class="docutils literal notranslate"><span class="pre">PYTHON</span></code>.</li>
<li><code class="docutils literal notranslate"><span class="pre">word.replace('n',</span> <span class="pre">'n!!!')</span></code> returns <code class="docutils literal notranslate"><span class="pre">Python!!!</span></code></li>
</ol>
<p>Chaining the methods together as <code class="docutils literal notranslate"><span class="pre">word.replace('n',</span> <span class="pre">'n!!!').upper()</span></code>
returns <code class="docutils literal notranslate"><span class="pre">PYTHON!!!</span></code>.</p>
<p class="last">What would <code class="docutils literal notranslate"><span class="pre">word.lower().strip('p').find('t')</span></code> return?</p>
</span>
</span>
<span class="section" id="strings-are-immutable">
<h2>7.5.2. Strings Are Immutable<a class="headerlink" href="#strings-are-immutable" title="Permalink to this headline">¶</a></h2>
<p>As we learned, strings are <strong>immutable</strong>. Therefore, string methods will NOT
change the value of a string itself. Instead, they <strong>return</strong> a new string that
is the result of the operation.</p>
<p>Let’s take a look at this behavior with the <code class="docutils literal notranslate"><span class="pre">lower()</span></code> and <code class="docutils literal notranslate"><span class="pre">replace()</span></code>
methods.</p>
<span class="admonition-example admonition alert alert-info">
<h4>Example: </h4>
<span class="highlight-python notranslate"><pre><span></span><span class="n">nonprofit</span> <span class="o">=</span> <span class="s2">"LaunchCode"</span>
<span class="n">lowercase</span> <span class="o">=</span> <span class="n">nonprofit</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span>
<span class="n">meal_plan</span> <span class="o">=</span> <span class="n">nonprofit</span><span class="o">.</span><span class="n">replace</span><span class="p">(</span><span class="s1">'a'</span><span class="p">,</span> <span class="s1">''</span><span class="p">)</span>

<span class="nb">print</span><span class="p">(</span><span class="n">lowercase</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="n">meal_plan</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="n">nonprofit</span><span class="p">)</span>
</pre></span>

<h4>Console Output:</h4>
<span class="last highlight-none notranslate"><span class="highlight"><pre><span></span>launchcode
LunchCode
LaunchCode
</pre></span>
</span>
</span>
<p>Note the following:</p>
<ol class="arabic simple">
<li>In line 2, <code class="docutils literal notranslate"><span class="pre">nonprofit.lower()</span></code> evaluates to <code class="docutils literal notranslate"><span class="pre">"launchcode"</span></code> and assigns
that string to the variable <code class="docutils literal notranslate"><span class="pre">lowercase</span></code>.</li>
<li>In line 3, <code class="docutils literal notranslate"><span class="pre">nonprofit.replace('a',</span> <span class="pre">'')</span></code> removes the letter <code class="docutils literal notranslate"><span class="pre">'a'</span></code> and assigns
a new string to <code class="docutils literal notranslate"><span class="pre">meal_plan</span></code>.</li>
<li>Despite the actions in lines 2 and 3, the value of <code class="docutils literal notranslate"><span class="pre">nonprofit</span></code> stays the
same.</li>
</ol>
<p>This will be true for EVERY string method. Each method creates a <strong>brand new
string</strong>, which we can print to the screen or assign to a variable. The
original string never changes.</p>
</span>
<span class="section" id="check-your-understanding">
<h2>7.5.3. Check Your Understanding<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/string-methods.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
Go to [the textbook](https://education.launchcode.org/lchs/chapters/strings/string-methods.html#check-your-understanding) to CYU.
