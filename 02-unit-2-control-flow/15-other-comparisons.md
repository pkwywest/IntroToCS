<h2>5.3.2. Other Comparisons<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/boolean-expressions.html#other-comparisons" title="Permalink to this headline">¶</a></h2>
<p id="index-3">The <code class="docutils literal notranslate"><span class="pre">==</span></code> operator is one of seven common <strong>comparison operators</strong>.</p>
<h4>Note:</h4>
<p class="last">Remember: The values on either side of an operator are called <strong>operands</strong>.</p>

<span id="index-5"></span><table border="0" class="colwidths-auto table table-striped" id="id1">
<h2><span class="caption-text">Comparison Operators</span><a class="headerlink" href="https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/boolean-expressions.html#id1" title="Permalink to this table">¶</a></h2>
<thead valign="bottom">
<tr class="row-odd"><th class="head">Operator</th>
<th class="head">Description</th>
<th class="head">Examples Returning <code class="docutils literal notranslate"><span class="pre">True</span></code></th>
<th class="head">Examples Returning <code class="docutils literal notranslate"><span class="pre">False</span></code></th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td>Equal (<code class="docutils literal notranslate"><span class="pre">==</span></code>)</td>
<td>Returns <code class="docutils literal notranslate"><span class="pre">True</span></code> if two compared values (operands) are equal, and <code class="docutils literal notranslate"><span class="pre">False</span></code> otherwise.</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">7</span> <span class="pre">==</span> <span class="pre">3</span> <span class="pre">+</span> <span class="pre">4</span></code></p>
<p><code class="docutils literal notranslate"><span class="pre">'ab'</span> <span class="pre">==</span> <span class="pre">'a'+'b'</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">"dog"</span> <span class="pre">==</span> <span class="pre">"dog"</span></code></p>
</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">7</span> <span class="pre">==</span> <span class="pre">5</span></code></p>
<p><code class="docutils literal notranslate"><span class="pre">'dog'</span> <span class="pre">==</span> <span class="pre">'cat'</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'cat'</span> <span class="pre">==</span> <span class="pre">'Cat'</span></code></p>
</td>
</tr>
<tr class="row-odd"><td>Not equal (<code class="docutils literal notranslate"><span class="pre">!=</span></code>)</td>
<td>Returns <code class="docutils literal notranslate"><span class="pre">True</span></code> if two values (operands) are NOT equal, and <code class="docutils literal notranslate"><span class="pre">False</span></code> otherwise.</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">7</span> <span class="pre">!=</span> <span class="pre">5</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">"dog"</span> <span class="pre">!=</span> <span class="pre">"cat"</span></code></p>
</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">7</span> <span class="pre">!=</span> <span class="pre">7</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">"dog"</span> <span class="pre">!=</span> <span class="pre">"dog"</span></code></p>
</td>
</tr>
<tr class="row-even"><td>Greater than (<code class="docutils literal notranslate"><span class="pre">&gt;</span></code>)</td>
<td>Returns <code class="docutils literal notranslate"><span class="pre">True</span></code> if the left-hand value (operand) is greater than the right-hand operand, and <code class="docutils literal notranslate"><span class="pre">False</span></code> otherwise.</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">7</span> <span class="pre">&gt;</span> <span class="pre">5</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'b'</span> <span class="pre">&gt;</span> <span class="pre">'a'</span></code></p>
</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">7</span> <span class="pre">&gt;</span> <span class="pre">7</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'a'</span> <span class="pre">&gt;</span> <span class="pre">'b'</span></code></p>
</td>
</tr>
<tr class="row-odd"><td>Less than (<code class="docutils literal notranslate"><span class="pre">&lt;</span></code>)</td>
<td>Returns <code class="docutils literal notranslate"><span class="pre">True</span></code> if the left-hand operand is less than the right-hand operand, and <code class="docutils literal notranslate"><span class="pre">False</span></code> otherwise.</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">5</span> <span class="pre">&lt;</span> <span class="pre">7</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'a'</span> <span class="pre">&lt;</span> <span class="pre">'b'</span></code></p>
</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">15</span> <span class="pre">&lt;</span> <span class="pre">15</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'b'</span> <span class="pre">&lt;</span> <span class="pre">'a'</span></code></p>
</td>
</tr>
<tr class="row-even"><td>Greater than or equal (<code class="docutils literal notranslate"><span class="pre">&gt;=</span></code>)</td>
<td>Returns <code class="docutils literal notranslate"><span class="pre">True</span></code> if the left-hand operand is greater than or equal to the right-hand operand, and <code class="docutils literal notranslate"><span class="pre">False</span></code> otherwise.</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">7</span> <span class="pre">&gt;=</span> <span class="pre">5</span></code></p>
<p><code class="docutils literal notranslate"><span class="pre">7</span> <span class="pre">&gt;=</span> <span class="pre">7</span></code></p>
<p><code class="docutils literal notranslate"><span class="pre">'b'</span> <span class="pre">&gt;=</span> <span class="pre">'a'</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'b'</span> <span class="pre">&gt;=</span> <span class="pre">'b'</span></code></p>
</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">5</span> <span class="pre">&gt;=</span> <span class="pre">7</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'a'</span> <span class="pre">&gt;=</span> <span class="pre">'b'</span></code></p>
</td>
</tr>
<tr class="row-odd"><td>Less than or equal (<code class="docutils literal notranslate"><span class="pre">&lt;=</span></code>)</td>
<td>Returns <code class="docutils literal notranslate"><span class="pre">True</span></code> if the left-hand value is less than or equal to the right-hand value, and <code class="docutils literal notranslate"><span class="pre">False</span></code> otherwise.</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">5</span> <span class="pre">&lt;=</span> <span class="pre">7</span></code></p>
<p><code class="docutils literal notranslate"><span class="pre">5</span> <span class="pre">&lt;=</span> <span class="pre">5</span></code></p>
<p><code class="docutils literal notranslate"><span class="pre">'a'</span> <span class="pre">&lt;=</span> <span class="pre">'b'</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'a'</span> <span class="pre">&lt;=</span> <span class="pre">'a'</span></code></p>
</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">7</span> <span class="pre">&lt;=</span> <span class="pre">5</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'b'</span> <span class="pre">&lt;=</span> <span class="pre">'a'</span></code></p>
</td>
</tr>
<tr class="row-even"><td><code class="docutils literal notranslate"><span class="pre">in</span></code></td>
<td>Returns <code class="docutils literal notranslate"><span class="pre">True</span></code> if the left-hand value is found inside the right-hand value, and <code class="docutils literal notranslate"><span class="pre">False</span></code> otherwise.
This operator does NOT work for the <code class="docutils literal notranslate"><span class="pre">int</span></code> or <code class="docutils literal notranslate"><span class="pre">float</span></code> data types.</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">'a'</span> <span class="pre">in</span> <span class="pre">'Happy'</span></code></p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'stop'</span> <span class="pre">in</span> <span class="pre">'unstoppable'</span></code></p>
</td>
<td><p class="first"><code class="docutils literal notranslate"><span class="pre">'A'</span> <span class="pre">in</span> <span class="pre">'apple'</span></code> (case matters)</p>
<p class="last"><code class="docutils literal notranslate"><span class="pre">'oy'</span> <span class="pre">in</span> <span class="pre">'you'</span></code> (order matters)</p>
</td>
</tr>
</tbody>
</table>
