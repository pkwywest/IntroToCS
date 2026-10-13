
<h1>5.1. Decision Making</h1>
<p>One of the key features of any programming language is the ability to decide
whether to run a segment of code. This means you can execute a set of
statements <strong>only if</strong> a given condition is met.</p>

<h4>Example</h4>
<p class="last">Consider an application that reminds you when you have an overdue book. The app sends you a message <strong>only if</strong> the due date has passed *and* you have not returned the book.</p>

<p>The <strong>condition</strong> in the example above depends on the status of the book. If the
condition is true (the book is overdue), a message gets sent. If the condition
is false, then the app does not pester you.</p>
<p>In general, we set up decision making in Python by using the following
structure:</p>
<table class="highlighttable"><tbody><tr><td class="linenos"><pre>1
2
3
4</pre></td><td class="code"><pre><span></span><span class="k">if</span> <span class="n">condition_is_true</span><span class="p">:</span>
   <span class="c1"># Run this code</span>
<span class="k">else</span><span class="p">:</span>
   <span class="c1"># Run this other code</span>
</pre>
</td></tr></tbody></table>




<p>We will dive into the details soon, but first we need to understand how Python
determines if a condition is true or false.</p>


