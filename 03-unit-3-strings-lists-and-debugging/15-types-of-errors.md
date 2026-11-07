<span class="section" id="types-of-errors">
<h1>9.2. Types of Errors<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/errors-and-debugging/error-types.html#types-of-errors" title="Permalink to this headline">¶</a></h1>
<p>Each type of error—syntax, runtime, and logic—shows itself in a different
way. Also, some strategies may be more useful for certain types of errors
compared to others.</p>
<span class="section" id="stages-for-running-a-python-program">
<h2>9.2.1. Stages for Running a Python Program<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/errors-and-debugging/error-types.html#stages-for-running-a-python-program" title="Permalink to this headline">¶</a></h2>
<p>In order to understand programming errors, we should understand that code gets
executed in two stages.</p>
<span class="section" id="stage-1-parsing">
<h3>9.2.1.1. Stage 1 - Parsing<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/errors-and-debugging/error-types.html#stage-1-parsing" title="Permalink to this headline">¶</a></h3>
<p id="index-0">Before code can be run, it must be validated and prepared for execution. This is
known as the <strong>parsing stage</strong>. Think of it like the pre-flight checklist
pilots use before taking off. If errors are found, the plane stays on the
ground.</p>
<p>When we click <i>Run</i> to start our code, parsing begins. A lot of detailed tasks
happen behind the scenes during this process, but we just need to know that
parsing checks the syntax and structure of the code. If any mistakes are found,
the program does not launch.</p>
</span>
<span class="section" id="stage-2-execution">
<h3>9.2.1.2. Stage 2 - Execution<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/errors-and-debugging/error-types.html#stage-2-execution" title="Permalink to this headline">¶</a></h3>
<p>If parsing finishes without finding any errors, the program is ready to run.
During the <strong>execution stage</strong>, the statements written into our code—printing
to the console, prompting the user for input, making calculations, etc.—get
carried out. Think of this stage as the plane taking flight.</p>
</span>
</span>
<span class="section" id="syntax-errors">
<h2>9.2.2. Syntax Errors<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/errors-and-debugging/error-types.html#syntax-errors" title="Permalink to this headline">¶</a></h2>
<p id="index-1">Python can only run a program if the code is <i>syntactically correct</i>.
<strong>Syntax</strong> refers to the structure of a language (spoken, programming, or
otherwise) and the rules about that structure. For example, in English,
a sentence must begin with a capital letter and end with some type of
punctuation mark.</p>
<p id="index-2">A <strong>syntax error</strong> occurs when we break one of the rules for a given language.</p>
<span class="admonition-examples admonition alert alert-info">
<h4>Examples:</h4>
<blockquote><p>this sentence contains a syntax error.</p>
<p>So does this one</p>
<p>Here is a Python syntax error:</p>
<span class="last highlight-Python notranslate"><span class="highlight"><pre><span></span><span class="n">printt</span><span class="p">(</span><span class="s2">"Hello, World!"</span><span class="p">)</span>
</pre></span>

</span></blockquote>
</span>
<p>For most readers, a few syntax errors are not a big problem. Our brains are
flexible enough to figure out a sentence even if it contains one or more syntax
errors.</p>
<p>Programming languages are not so forgiving. If there is a single syntax error
anywhere in our program, Python will display an error message and immediately
quit. Since syntax is checked during the parsing stage, these errors are
found first.</p>
<p>As you completed the coding exercises in the last several chapters, you
probably spent some time tracking down syntax errors. As you gain experience,
you will make fewer of these mistakes, but they will never disappear completely.
However, you will get good at quickly finding syntax errors.</p>
<span class="admonition-try-it admonition alert alert-info">
<h4>Try It!</h4>
<p>Find the syntax errors in the program.</p>

```python.run
# Run the code to generate an error message.
# Find and fix only ONE syntax error at a time.

day = "Wednesday'
print(day
```
<ol class="last arabic simple">
<li>What syntax errors did you find?</li>
<li>What was the error message provided by Python in each case?</li>
<li>Pay attention to any line numbers given in the error message.</li>
</ol>
</span>
</span>
<span class="section" id="runtime-errors">
<span id="runtime-error"></span><h2>9.2.3. Runtime Errors<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/errors-and-debugging/error-types.html#runtime-errors" title="Permalink to this headline">¶</a></h2>
<span class="target" id="index-3"></span><p id="index-4">Once the syntax for your code is correct, the program launches. However,
mistakes can still occur and cause the program to crash. These mistakes are
called <strong>runtime errors</strong> because they do not appear until we run the program.
The errors are also called <strong>exceptions</strong> because they usually indicate that
something exceptional (and bad) has happened.</p>
<p>Runtime errors occur during the execution phase of a program, so we only
see them after <i>all</i> syntax mistakes are fixed.</p>
<p>Common runtime errors include:</p>
<ol class="arabic simple">
<li>Misspelling a variable name.</li>
<li>Using an index value that is too large for a given string or list.</li>
<li>Incorrect math operations (like dividing by zero).</li>
<li>Comparing different data types.</li>
</ol>
<span class="admonition-examples admonition alert alert-info">
<h4>Examples:</h4>
<p>Run the following code to produce an error message. Read the message, fix
the error, then re-run the program.</p>
<p>Continue this process until no more error messages appear. Fix only one
error at a time.</p>

```python.run
# Run the program to generate an error message.
# Fix only ONE error at a time, and re-run the program after each fix.

first_Name = "Jack"
word = 'Rutabaga'
number = 25

print(first_name)
print(word[25])
print(number/0)
print(number > word)

```
<p class="last">Make a note of name (e.g. <code class="docutils literal notranslate"><span class="pre">IndexError</span></code>) given to each of the runtime
errors you find in the code. Also notice that the error message gives you
the line number where the mistake occurred.</p>
</span>
<p>The <i>syntax</i> in the code is correct, but when the program runs, an error occurs
that Python cannot solve. For example, on line 8, we try to print the value
<code class="docutils literal notranslate"><span class="pre">first_name</span></code>, but the variable does not exist! (In line 4, we defined
<code class="docutils literal notranslate"><span class="pre">first_Name</span></code> instead).</p>
</span>
<span class="section" id="logic-errors">
<span id="logic-error"></span><h2>9.2.4. Logic Errors<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/errors-and-debugging/error-types.html#logic-errors" title="Permalink to this headline">¶</a></h2>
<span class="target" id="index-5"></span><p id="index-6">The third type of error is the <strong>logic error</strong> (sometimes called a <strong>semantic
error</strong>). If there is a logic error in our code, the program runs successfully
and no error messages appear. However, the program does not work as intended.</p>
<p>The key characteristic of logic errors is that the program we wrote is not the
program we wanted. The code runs just fine, but it does not solve the problem
we need.</p>
<p>Let’s take a look at two examples of logic errors:</p>
<span class="admonition-examples admonition alert alert-info">
<h4>Examples: </h4>
<ol class="last arabic">
<li><p class="first">We can use a conditional to tell us if an integer is even or odd:</p>
<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="code"><span class="highlight"><pre><span></span><span class="n">num</span> <span class="o">=</span> <span class="mi">25</span>

<span class="k">if</span> <span class="n">num</span><span class="o">%</span><span class="mi">2</span> <span class="o">==</span> <span class="mi">0</span><span class="p">:</span>
   <span class="nb">print</span><span class="p">(</span><span class="s2">"The number </span><span class="si">{0}</span><span class="s2"> is odd"</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="n">num</span><span class="p">))</span>
<span class="k">else</span><span class="p">:</span>
   <span class="nb">print</span><span class="p">(</span><span class="s2">"The number </span><span class="si">{0}</span><span class="s2"> is even"</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="n">num</span><span class="p">))</span>
</pre></span>
</td></tr></tbody></table></span>
<p><strong>Console Output</strong></p>
<span class="highlight-none notranslate"><span class="highlight"><pre><span></span>The number 25 is even.
</pre></span>
</span>
</li>
<li><p class="first">To calculate our daily pay based on our weekly pay, we might try:</p>

<span class="highlight-python notranslate"><table class="highlighttable"><tbody><tr><td class="code"><span class="highlight"><pre><span></span><span class="n">weekly_pay</span> <span class="o">=</span> <span class="mi">600</span>

<span class="n">daily_pay</span> <span class="o">=</span> <span class="n">weekly_pay</span> <span class="o">/</span> <span class="mi">7</span>
<span class="nb">print</span><span class="p">(</span><span class="n">daily_pay</span><span class="p">)</span>
</pre></span>
</td></tr></tbody></table></span>
<h4>Console Output:</h4>
<span class="last highlight-none notranslate"><span class="highlight"><pre><span></span>85.71428571428571
</pre>
</span>
</span>
</li>
</ol>
</span>
<p>In the first example, the value <code class="docutils literal notranslate"><span class="pre">25</span></code> is odd, but our program calls it even.
The syntax of the code is perfectly correct, and no runtime errors crash the
program, but it gives us the wrong answer. The <i>logic</i> of the code is faulty.
Since we know what the answer <i>should</i> be for <code class="docutils literal notranslate"><span class="pre">25</span></code>, we can use that knowledge
to help us correct our code. (There are several ways to fix the error—try to
identify one option).</p>
<p>In the second example, the result surprises us because we thought we were
making at least $100 per day (assuming we work Monday through Friday).
According to the program, though, we only earn about $85 per day. The logic
error occurs because we divided our weekly pay by 7 instead of the 5 days we
actually came in to work.</p>
<p>Identifying logic errors can be tricky because unlike syntax and runtime
problems, running the program produces no error messages that help us identify
the issue. We must examine the output of the program and work backward to
figure out what our code is doing wrong.</p>
</span>
<span class="section" id="check-your-understanding">
<h2>9.2.5. Check Your Understanding<a class="headerlink" href="https://education.launchcode.org/lchs/chapters/errors-and-debugging/error-types.html#check-your-understanding" title="Permalink to this headline">¶</a></h2>
Go to [the textbook](https://education.launchcode.org/lchs/chapters/errors-and-debugging/error-types.html#check-your-understanding) to CYU
</span>

