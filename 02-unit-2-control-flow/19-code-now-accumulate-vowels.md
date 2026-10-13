<p>In the slightly earlier years of the internet (think 2008ish?) a common method of dealing with abusive or inane comments on a message board or comment section was called "disemvoweling". The idea was to take a user's post and remove all of the vowels. </p>

<p>For example, the text:
<blockquote>I'm not your biggest fan, Steve...</blockquote>
would be rendered as:
<blockquote>'m nt yr bggst fn, Stv...</blockquote>

<p>Now, it turns out that this doesn't necessarily help with content moderation, but we can still take it as a bit of a challenge to use the accumulator pattern</p>

<p>Work with a partner to finish this program</p>

```python.run
message = "I'm not your biggest fan, Steve..."
vowels = "AaEeIiOoUu"
no_vowel_message = ""

for char in message:
    if char ???:
        no_vowel_message +=  
print(no_vowel_message)
#See above for what the output should be.
```