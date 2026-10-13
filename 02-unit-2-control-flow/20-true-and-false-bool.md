
<h1>5.2. Data Type for <code>True</code> and <code>False</code></h1>

<p>In order for us to build code that can make decisions, we need to understand how programming languages represent <strong>true</strong> and <strong>false</strong>.</p>

<h4>Example:</h4>  

<p>Run the following code and examine the output:</p> 

```python.run
input("Press Enter to Continue")  
print('dog' == 'cat')  
print(3 < 4)  
print(3 > 10)  
print('dog' != 'cat')  
```
<p>In the code above, we make four <strong>comparisons</strong> and then print the results to the
console. Python evaluates each comparison as being either <code>True</code> or<code>False</code>.</p>
<ol class="arabic simple">
<li>In line 1, the <strong>equality operator</strong> <code class="docutils literal notranslate"><span class="pre">==</span></code> compares the strings <code class="docutils literal notranslate"><span class="pre">'dog'</span></code>
and <code class="docutils literal notranslate"><span class="pre">'cat'</span></code>. Since these are NOT the same, the comparison returns the
value <code class="docutils literal notranslate"><span class="pre">False</span></code>.</li>
<li>In line 2, the operator <code class="docutils literal notranslate"><span class="pre">&lt;</span></code> compares the values of 3 and 4. Since 3 is
indeed less than 4, comparison returns the result <code class="docutils literal notranslate"><span class="pre">True</span></code>.</li>
<li>The comparison in line 3 returns <code class="docutils literal notranslate"><span class="pre">False</span></code>, since 3 is NOT larger than 10.</li>
<li>In line 4, the <code class="docutils literal notranslate"><span class="pre">!=</span></code> operator stands for “not equal”, so
<code class="docutils literal notranslate"><span class="pre">'dog'</span> <span class="pre">!=</span> <span class="pre">'cat'</span></code> returns <code class="docutils literal notranslate"><span class="pre">True</span></code>, while something like <code class="docutils literal notranslate"><span class="pre">3</span> <span class="pre">!=</span> <span class="pre">3</span></code> would
return <code class="docutils literal notranslate"><span class="pre">False</span></code>.</li>
</ol>


<h2>5.2.1. Identify <code class="docutils literal notranslate"><span class="pre">True</span></code> and <code class="docutils literal notranslate"><span class="pre">False</span></code></h2>
<p>Recall that the <code class="docutils literal notranslate"><span class="pre">type()</span></code> function tells us the data type of what’s inside
the <code class="docutils literal notranslate"><span class="pre">()</span></code>.</p>
<p>Run the code below to identify the data type for <code class="docutils literal notranslate"><span class="pre">True</span></code> and <code class="docutils literal notranslate"><span class="pre">False</span></code>.</p>

```python.run
input("Press enter to begin")
print(3 < 4)
print(type(3 < 4))

print('dog' == 'cat')
print(type('dog' == 'cat'))
```

<p>Hmm! In the previous chapter, we learned about three data types—<code class="docutils literal notranslate"><span class="pre">int</span></code>,
<code class="docutils literal notranslate"><span class="pre">float</span></code>, and <code class="docutils literal notranslate"><span class="pre">string</span></code>. The first two deal with numbers, while <code class="docutils literal notranslate"><span class="pre">string</span></code>
deals with collections of characters.</p>
<p id="index-0">To this, we will add the data type <code class="docutils literal notranslate"><span class="pre">bool</span></code>, which stands for
<strong>boolean value</strong>.</p>


<h3>5.2.1.1. Boolean Values</h3>
<p id="index-1">There are only two boolean values—<code class="docutils literal notranslate"><span class="pre">True</span></code> and <code class="docutils literal notranslate"><span class="pre">False</span></code>.</p>
<h4>Note:</h4>
<p class="last">Capitalization matters! Since Python is case-sensitive, <code class="docutils literal notranslate"><span class="pre">true</span></code> and
<code class="docutils literal notranslate"><span class="pre">false</span></code> are NOT valid boolean values.</p>

<p>The values <code class="docutils literal notranslate"><span class="pre">True</span></code> and <code class="docutils literal notranslate"><span class="pre">False</span></code> are NOT strings. We can see this by printing
another set of <code class="docutils literal notranslate"><span class="pre">type()</span></code> results:</p>   

<h4>Example</h4>    

```
print(type(True))
print(type("True"))
print(True == "True")
```

<h4>Console Output</h4>
```
<class 'bool'>
<class 'str'>
False
```

<p>Putting quotes around boolean values (<code class="docutils literal notranslate"><span class="pre">"True"</span></code> and <code class="docutils literal notranslate"><span class="pre">"False"</span></code>) makes them
strings, just like <code class="docutils literal notranslate"><span class="pre">"1234"</span></code> is a string rather than an <code class="docutils literal notranslate"><span class="pre">int</span></code> data type.</p>
<p>Line 3 shows that even though they look similar, <code class="docutils literal notranslate"><span class="pre">True</span></code> and <code class="docutils literal notranslate"><span class="pre">"True"</span></code> are
NOT the same! <code class="docutils literal notranslate"><span class="pre">str</span></code> and <code class="docutils literal notranslate"><span class="pre">bool</span></code> are different data types.</p>

<h3>5.2.1.2. Data Type Review</h3>
<ol class="arabic simple">
<li>The string (<code class="docutils literal notranslate"><span class="pre">str</span></code>) data type represents a collection of characters.</li>
<li>The integer (<code class="docutils literal notranslate"><span class="pre">int</span></code>) data type represents a whole number.</li>
<li>The float (<code class="docutils literal notranslate"><span class="pre">float</span></code>) data type represents a decimal value.</li>
<li>The boolean (<code class="docutils literal notranslate"><span class="pre">bool</span></code>) data type represents <code class="docutils literal notranslate"><span class="pre">True</span></code> or <code class="docutils literal notranslate"><span class="pre">False</span></code>.</li>
</ol>
