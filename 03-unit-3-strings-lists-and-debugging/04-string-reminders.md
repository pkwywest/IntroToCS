
<h1>7.1. Strings as Collections<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/strings-as-collections.html#strings-as-collections" title="https://education.launchcode.org/lchs/chapters/strings/strings-as-collections.html#strings-as-collections">¶</a></h1>
<p>Throughout the first chapters of this book, we use strings to represent words,
phrases, or characters we want to print. Our first definition of a string is
simple: <strong>a string is a sequence of characters inside quotes</strong>.</p>
<p>In this chapter we explore strings in much more detail.</p>

<h2>7.1.1. Collection Data Types<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/strings-as-collections.html#collection-data-types" title="Permalink to this headline">¶</a></h2>
<span class="target" id="index-0"></span><p id="index-1">Strings are an example of a <strong>collection data type</strong>. <strong>Collections</strong> are built
from smaller, individual pieces. Other data types like <code class="docutils literal notranslate"><span class="pre">int</span></code>, <code class="docutils literal notranslate"><span class="pre">float</span></code>, and
<code class="docutils literal notranslate"><span class="pre">bool</span></code> do NOT contain any smaller parts.</p>
<p>Depending on what we are doing, we can treat a collection data type as a single
object, like a cardboard box, or we can dig into the collection and access its
smaller parts (searching through the box).</p>
<p id="index-2">A <strong>character</strong> is a string that contains exactly one element, such as <code class="docutils literal notranslate"><span class="pre">'a'</span></code>,
<code class="docutils literal notranslate"><span class="pre">"?"</span></code>, or even <code class="docutils literal notranslate"><span class="pre">"</span> <span class="pre">"</span></code> (a single space character).</p>
<p>Strings are built out of these single characters. In this way, strings can be
broken down into smaller pieces.</p>
![image description goes here](https://education.launchcode.org/lchs/_images/python-string.png)
<img alt="The string &quot;Python&quot; broken down into individual letters." src="../../_images/python-string.png">
<p class="caption"><span class="caption-text">The string “Python” is made up of 6 characters, each of which is a string of
length 1.</span></p>

<h2>7.1.2. Ordered Collections<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/strings-as-collections.html#ordered-collections" title="Permalink to this headline">¶</a></h2>
<p id="index-3">We also call strings <strong>ordered collections</strong> of characters. This means that the
individual characters in the string follow a particular order from left to
right. The string <code class="docutils literal notranslate"><span class="pre">"LaunchCode"</span></code> is different from the string
<code class="docutils literal notranslate"><span class="pre">"CodeLaunch"</span></code>, even though they contain the exact same characters.</p>

<h2>7.1.3. Collection Length<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/strings-as-collections.html#collection-length" title="Permalink to this headline">¶</a></h2>
<p id="index-4">Strings can contain any number of characters, and we often need to determine
how many are in the collection. Fortunately, Python gives us a convenient
function to return this value.</p>
<p>The <strong>length function</strong>, <code class="docutils literal notranslate"><span class="pre">len()</span></code>, returns the number of elements inside of a
collection. We can put the collection itself inside the parentheses, like
<code class="docutils literal notranslate"><span class="pre">len('hello')</span></code>, or we can use a variable.</p>

<h4>Example:</h4>
<pre><span></span><span class="n">text</span> <span class="o">=</span> <span class="s2">"Don't count the number of characters yourself. Python will do it for you!"</span>

<span class="n">length_of_text</span> <span class="o">=</span> <span class="nb">len</span><span class="p">(</span><span class="n">text</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="n">length_of_text</span><span class="p">)</span>
</pre>
<h4>Console Output: </h4>
<pre><span></span>73
</pre>
<p>Note that any spaces in a string also count as characters.</p>


<h3>7.1.3.1. The Empty String<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/strings-as-collections.html#the-empty-string" title="Permalink to this headline">¶</a></h3>
<p id="index-5">A string that contains no characters, called the <strong>empty string</strong>, is still
considered a string. It simply contains zero characters and is represented by
<code class="docutils literal notranslate"><span class="pre">''</span></code> or <code class="docutils literal notranslate"><span class="pre">""</span></code> (two single or two double quotes with nothing in between).</p>
<p>We used an empty string before, when we practiced the
<a class="reference internal" href="https://education.launchcode.org/lchs/chapters/loops/accumulator-pattern.html#accumulator-pattern"><span class="std std-ref">accumulator pattern</span></a>.</p>

<h2>7.1.4. Quote Reminder<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/strings/strings-as-collections.html#quote-reminder" title="Permalink to this headline">¶</a></h2>
<p>Recall from the <a  href="https://education.launchcode.org/lchs/chapters/data-and-variables/values-and-data-types.html#quote-reminder"><span class="std std-ref">Data and Variables</span></a> chapter that we can
use single quotes around a string (<code class="docutils literal notranslate"><span class="pre">'hello'</span></code>), double quotes (<code class="docutils literal notranslate"><span class="pre">"hello"</span></code>),
or triple quotes (<code class="docutils literal notranslate"><span class="pre">'''hello'''</span></code> and <code class="docutils literal notranslate"><span class="pre">"""hello"""</span></code>), as long as we start and
end with the same type.</p>
<p>Why have three options?</p>
<ol class="arabic">
<li><p class="first">We can include quote characters inside a string, as long as we use a
different type around the entire collection. For example, <code class="docutils literal notranslate"><span class="pre">"The</span> <span class="pre">teacher's</span>
<span class="pre">classroom."</span></code> or <code class="docutils literal notranslate"><span class="pre">'''"Quote</span> <span class="pre">from</span> <span class="pre">a</span> <span class="pre">book,</span> <span class="pre">with</span> <span class="pre">the</span> <span class="pre">author's</span> <span class="pre">name."'''</span></code>).</p>
</li>
<li><p class="first">Triple quotes allow us to create strings that cover multiple lines.</p>
<pre><span></span><span class="n">sentence</span> <span class="o">=</span> <span class="s1">'''This string covers</span>
<span class="s1">multiple lines.</span>
<span class="s1">Cool!'''</span>

<span class="nb">print</span><span class="p">(</span><span class="n">sentence</span><span class="p">)</span>
</pre>
<p><strong>Console Output</strong></p>
<pre><span></span>This string covers
multiple lines.
Cool!
</pre>