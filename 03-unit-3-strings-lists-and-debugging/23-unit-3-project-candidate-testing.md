<h1>Unit 3 Project: Candidate Testing<a class="headerlink" href="https://education.launchcode.org/lchs/assignments/candidate-quiz.html#assignment-1-candidate-testing" title="Permalink to this headline">¶</a></h1>
<p>You will create a console app to quiz fictional candidates for an astronaut
training program.</p>

<span class="section" id="requirements">
<h2>Requirements<a class="headerlink" href="#requirements" title="Permalink to this headline">¶</a></h2>
<p>By the END of this assignment, your program will:</p>
<ol class="arabic simple">
<li>Ask the candidate to enter their name.</li>
<li>Use a loop to ask five questions, one at a time, to the candidate.</li>
<li>Collect the candidate’s answers.</li>
<li>Check those answers for accuracy (case insensitive).</li>
<li>Display the results.</li>

<li>EXTRA CREDIT:</li>
<li>Calculate the candidate’s overall percentage.</li>
<li>Determine if the candidate did well enough to move on to the next round
(need 80% or better to pass).</li>
</ol>
</span>
<span class="section" id="part-1-minimum-viable-quiz">
<h2>Part 1: Minimum Viable Quiz<a class="headerlink" href="#part-1-minimum-viable-quiz" title="Permalink to this headline">¶</a></h2>
<ol class="arabic simple">
<li>Create variables for:<ol class="loweralpha">
<li>the candidate’s name</li>
<li>a quiz question</li>
<li>the correct answer</li>
<li>the candidate’s response</li>
</ol>
</li>
<li>Use <code class="docutils literal notranslate"><span class="pre">input()</span></code> to ask for the candidate’s name. Before moving to the next
step, use <code class="docutils literal notranslate"><span class="pre">print</span></code> to verify that your code correctly stores the
information.</li>
<li>Display the question and prompt the candidate for an answer. As before, use
<code class="docutils literal notranslate"><span class="pre">print</span></code> to verify that your program correctly stored the answer.</li>
<li>Check the candidate’s answer to see if it is correct.</li>
<li>Provide basic feedback to the candidate. This should include their name and
whether their answer was correct.</li>
</ol>
<p>Now remove the extra <code class="docutils literal notranslate"><span class="pre">print</span></code> statements from steps 2 &amp; 3. Before moving on to
part 2, TEST your small app to make sure it works properly.</p>
</span>
<span class="section" id="part-2-use-lists">
<h2>Part 2: Use Lists<a class="headerlink" href="#part-2-use-lists" title="Permalink to this headline">¶</a></h2>
<p>Now that your small app is working, expand it to deal with multiple questions.</p>
<ol class="arabic simple">
<li>Redefine your question and correct answer variables to be lists.</li>
<li>Fill these lists with the questions and answers shown in the table below.</li>
<li>You still need to ask for the candidate’s name.</li>
<li>Using bracket notation, select one question and use that to prompt the
candidate.</li>
<li>Compare the candidate’s response to the proper entry in the answers list.
Checking for the correct answer should be <i>case insensitive</i> (e.g. “Orbit”
is the same as “orbit”).</li>
<li>Replace the basic feedback with a <code class="docutils literal notranslate"><span class="pre">.format()</span></code> string.</li>
</ol>
<table border="0" class="table table-striped">

<thead valign="bottom">
<tr class="row-odd"><th class="head">Question</th>
<th class="head">Answer</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td>True or False: 5000 meters = 5 kilometers.</td>
<td>“True”</td>
</tr>
<tr class="row-odd"><td>(5 + 3)/2 * 10 = ?</td>
<td>“40”</td>
</tr>
<tr class="row-even"><td>Given the list <code class="docutils literal notranslate"><span class="pre">[8,</span> <span class="pre">"Orbit",</span> <span class="pre">"Fuel</span> <span class="pre">Level",</span> <span class="pre">45]</span></code>, what entry is at index 2?</td>
<td>“Fuel Level”</td>
</tr>
<tr class="row-odd"><td>Who was the first American woman in space?</td>
<td>“Sally Ride”</td>
</tr>
<tr class="row-even"><td>What is the minimum crew size for the International Space Station (ISS)?</td>
<td>“3”</td>
</tr>
</tbody>
</table>
</span>
<span class="section" id="part-3-use-iteration-to-ask-all-questions">
<h2>Part 3: Use Iteration to Ask All Questions<a class="headerlink" href="#part-3-use-iteration-to-ask-all-questions" title="Permalink to this headline">¶</a></h2>
<ol class="arabic simple">
<li>Add one or more loops to your code to ask <i>all</i> the questions in the quiz.</li>
<li>Use lists to collect and check <i>all</i> of the candidate’s answers.</li>
<li>Print the results.</li>

<li>EXTRA CREDIT:</li>
<li>Calculate the candidate’s score as a percentage.</li>
<li>Determine the candidate’s status (<code class="docutils literal notranslate"><span class="pre">ACCEPTED</span></code> or <code class="docutils literal notranslate"><span class="pre">NOT</span> <span class="pre">ACCEPTED</span></code>) based on
their score. The candidate needs to earn an 80% or higher to pass.</li>
</ol>
<p><i>Helpful hint!</i> To calculate the candidate’s percentage, use the equation:</p>
<blockquote>
<span>(Number of Correct Answers) / (Number of Questions) * 100</span></blockquote>
<span class="section" id="example-output">
<h3>Example Output<a class="headerlink" href="#example-output" title="Permalink to this headline">¶</a></h3>
<p>The output of the results should include the candidate’s name, their answers,
the correct answers, the final percentage, and whether or not the candidate
passed the quiz.</p>
<p>Your output does NOT have to look exactly like the sample, but it should be
close to the same format.</p>
<span class="highlight-none notranslate"><span class="highlight"><pre><span></span>Candidate Name: Can Twin
1) True or false: 5000 meters = 5 kilometers.
Your Answer: false
Correct Answer: true

2) (5 + 3)/2 * 10 = ?
Your Answer: 45
Correct Answer: 40

3) Given the array [8, "Orbit", "Fuel Level", 45], what entry is at index 2?
Your Answer: fuel level
Correct Answer: fuel level

4) Who was the first American woman in space?
Your Answer: sally ride
Correct Answer: sally ride

5) What is the minimum crew size for the International Space Station (ISS)?
Your Answer: 10
Correct Answer: 3

&gt;&gt;&gt; Overall Grade: 40% (2 of 5 responses correct) &lt;&lt;&lt;
&gt;&gt;&gt; Status: NOT ACCEPTED &lt;&lt;&lt;
</pre></span>
</span>
<span class="admonition-note admonition alert alert-info">
<h4>Note:</h4>
<p class="last">The output should change based on the candidate’s answers to each question.</p>
</span>
</span>
</span>
<span class="section" id="final-checks">
<h2>Final Checks<a class="headerlink" href="#final-checks" title="Permalink to this headline">¶</a></h2>
<p>Before submitting your assignment, make sure your program:</p>
<ol class="arabic simple">
<li>Does NOT consider the case when checking answers.</li>
<li>Includes at least one loop, one conditional, and one or two lists.</li>
<li>Uses <code class="docutils literal notranslate"><span class="pre">.format()</span></code> at least once for the output.</li>
<li>Correctly accepts or rejects a candidate based on their final score.</li>
</ol>
</span>
