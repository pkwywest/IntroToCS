<h1>8.4. List Methods<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/list-methods.html#list-methods" title="Permalink to this headline">¶</a></h1>
<p id="index-0">As with strings, Python provides us with useful <strong>methods</strong> for lists. These
methods will either <strong>change</strong> an existing list, <strong>return</strong> information about the
list, or <strong>create and return</strong> a new list.</p>
<span class="section" id="common-list-methods">
<h2>8.4.1. Common List Methods<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/list-methods.html#common-list-methods" title="Permalink to this headline">¶</a></h2>
<p>Here is a sample of the most frequently used list methods. More complete lists
can be found here:</p>
<ol class="arabic simple">
<li><a class="reference external" href="https://www.w3schools.com/python/python_ref_list.asp" target="_blank">W3Schools<i class="fas fa-external-link-alt" aria-hidden="true"></i></a></li>
<li><a class="reference external" href="https://docs.python.org/3/tutorial/datastructures.html" target="_blank">Python.org<i class="fas fa-external-link-alt" aria-hidden="true"></i></a></li>
</ol>
<p>To see detailed examples for a particular method, click on its name.</p>
<table border="0" class="table table-striped" id="id2">
<h4>Methods That Return Information About The List:</h4>

<thead valign="bottom">
<tr class="row-odd"><th class="head">Method</th>
<th class="head">Syntax</th>
<th class="head">Description</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/count-examples.html#list-count-examples"><span class="std std-ref">count</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list_name.count(value)</span></code></td>
<td>Returns the number of elements in the list that match <code class="docutils literal notranslate"><span class="pre">value</span></code>.</td>
</tr>
<tr class="row-odd"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/index-examples.html#list-index-examples"><span class="std std-ref">index</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list_name.index(value)</span></code></td>
<td>Returns the index of the FIRST occurrence of <code class="docutils literal notranslate"><span class="pre">value</span></code> in the list. If
the value is not in the list, Python throws an error.</td>
</tr>
</tbody>
</table>
<table border="0" class="table table-striped" id="id3">
<h4>Methods That Rearrange The Entries In The List:</h4>

<thead valign="bottom">
<tr class="row-odd"><th class="head">Method</th>
<th class="head">Syntax</th>
<th class="head">Description</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/reverse-and-sort-examples.html#list-reverse-example"><span class="std std-ref">reverse</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list_name.reverse()</span></code></td>
<td>Reverses the order of the elements in a list.</td>
</tr>
<tr class="row-odd"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/reverse-and-sort-examples.html#list-sort-examples"><span class="std std-ref">sort</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list_name.sort()</span></code></td>
<td>Arranges the elements of a list into increasing or decreasing order.</td>
</tr>
</tbody>
</table>
<table border="0" class="table table-striped" id="id4">
<h4>Methods That Add Or Remove Entries From A List:</h4>

<thead valign="bottom">
<tr class="row-odd"><th class="head">Method</th>
<th class="head">Syntax</th>
<th class="head">Description</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/append-insert-examples.html#list-append-examples"><span class="std std-ref">append</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list_name.append(value)</span></code></td>
<td>Adds <code class="docutils literal notranslate"><span class="pre">value</span></code> to the end of the list.</td>
</tr>
<tr class="row-odd"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/clear-pop-remove-examples.html#list-clear-examples"><span class="std std-ref">clear</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list_name.clear()</span></code></td>
<td>Removes all elements from a list.</td>
</tr>
<tr class="row-even"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/append-insert-examples.html#list-insert-examples"><span class="std std-ref">insert</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list_name.insert(index,</span> <span class="pre">value)</span></code></td>
<td>Adds <code class="docutils literal notranslate"><span class="pre">value</span></code> at the specified <code class="docutils literal notranslate"><span class="pre">index</span></code> in the list. This pushes
existing elements further down the list.</td>
</tr>
<tr class="row-odd"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/clear-pop-remove-examples.html#list-pop-examples"><span class="std std-ref">pop</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list_name.pop(index)</span></code></td>
<td>Removes and returns the element at the given <code class="docutils literal notranslate"><span class="pre">index</span></code> value. If no
<code class="docutils literal notranslate"><span class="pre">index</span></code> is provided, the last element in the list gets removed.</td>
</tr>
<tr class="row-even"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/clear-pop-remove-examples.html#list-remove-examples"><span class="std std-ref">remove</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list_name.remove(value)</span></code></td>
<td>Removes the FIRST element in a list that matches <code class="docutils literal notranslate"><span class="pre">value</span></code>.</td>
</tr>
</tbody>
</table>
<table border="0" class="table table-striped" id="id5">
<h4>Methods That Create New Lists:</h4>

<thead valign="bottom">
<tr class="row-odd"><th class="head">Method</th>
<th class="head">Syntax</th>
<th class="head">Description</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/list-methods/join-examples.html#list-join-examples"><span class="std std-ref">join</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">'connecter'.join(list_name)</span></code></td>
<td>Combines all the elements of a list into a string.</td>
</tr>
<tr class="row-odd"><td><a class="reference internal" href="https://education.launchcode.org/lchs/appendices/string-methods/split-list-examples.html#string-split-examples"><span class="std std-ref">split</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">'string'.split('delimiter')</span></code></td>
<td>Divides a string into smaller pieces, which are stored as separate
elements in a new list.</td>
</tr>
<tr class="row-even"><td><a class="reference external" href="https://education.launchcode.org/lchs/appendices/string-methods/split-list-examples.html#list-function"><span class="std std-ref">list</span></a></td>
<td><code class="docutils literal notranslate"><span class="pre">list(collection)</span></code></td>
<td>This is a function rather than a method, and it behaves similarly to
data conversion functions like <code class="docutils literal notranslate"><span class="pre">int()</span></code> and <code class="docutils literal notranslate"><span class="pre">str()</span></code>. The <code class="docutils literal notranslate"><span class="pre">list()</span></code>
function tries to convert the whatever is inside the <code class="docutils literal notranslate"><span class="pre">()</span></code> into a list.</td>
</tr>
</tbody>
</table>
</span>
<h2>8.4.2. Check Your Understanding<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/lists/list-methods.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
Go to [the textbook](https://education.launchcode.org/lchs/chapters/lists/list-methods.html#check-your-understanding) to CYU
