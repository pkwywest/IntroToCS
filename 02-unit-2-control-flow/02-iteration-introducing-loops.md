<h1>6.1. Iteration<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/iteration.html#iteration" title="Permalink to this headline">¶</a></h1>
<p>When repeating the same action over and over again, any human will eventually
make a mistake. Computers, on the other hand, possess the incredible ability to
carry out repetitive tasks without making mistakes.</p>
<p>Suppose you want to print out the integers 0 through 50. With the Python you
currently know, your program would look like this:</p>
<pre><span></span><span class="nb">print</span><span class="p">(</span><span class="mi">0</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="mi">1</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="mi">2</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="mi">3</span><span class="p">)</span>
<span class="nb">print</span><span class="p">(</span><span class="mi">4</span><span class="p">)</span>
<span class="c1"># and so on...</span>
</pre>
<p>Typing out this code is repetitive, boring, and also error-prone. Even
using copy-paste, the large amount of code makes it likely that we will make a
simple mistake, such as skipping a number or misspelling <code class="docutils literal notranslate"><span class="pre">print</span></code>.</p>
<p>The code is also hard to modify. If we want to make a simple change—such as
printing all the way to 100, or only printing even numbers—then we are forced
to update a large number of lines.</p>
<p id="index-0">Programming languages provide tools that allow us to repeat a sequence of
statements in a much simpler way.</p>
<p>Repeating the same set of statements again and again is called
<strong>iteration</strong>. This chapter explores two ways Python makes iteration simple and
flexible—the <code class="docutils literal notranslate"><span class="pre">for</span></code> and <code class="docutils literal notranslate"><span class="pre">while</span></code> loops.</p>
<p>To give you a taste of what’s to come, here is how we could write the program
above using a <code class="docutils literal notranslate"><span class="pre">for</span></code> loop.</p>

```python.run
pause = input("Press Enter to Run")
for num in range(51):
  print(num)
```
<p>We will explore the details soon, but take a moment to marvel how simple this
program is compared to the one above!</p>

<span id="dry-code"></span><h2>6.1.1. Don’t Repeat Yourself<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/loops/iteration.html#don-t-repeat-yourself" title="Permalink to this headline">¶</a></h2>
<p id="index-1">Learning about iteration and loops gives us the chance to introduce one of the
most popular phrases in programming: <strong>Don’t Repeat Yourself</strong>, or <strong>DRY</strong>. A
common piece of advice from instructors and experienced programmers is that you
should “Keep your code DRY.”</p>
<p>Anytime you find yourself typing the same set of statements over and over
again in a program, little alarm bells should start going off in your head.
Instead of all that typing, consider how you could structure the process so
you only need to write the statements <strong>once</strong>.</p>
