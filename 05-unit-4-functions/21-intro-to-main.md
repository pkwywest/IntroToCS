<H1>main()</H1>
<H3>A way to avoid loose code from running.</H3>
<H5>And something that will make a lot more sense when you dip into OOP</H5>

```
def main():
   # Control code here...

if __name__ == "__main__":
   main()
```
<p>To avoid <i>loose code</i> running, we will frequently embed our code into a function called <code>main()</code>. By using a <code>main()</code> function, we are sure that the only code that runs is what we expect to run, and nothing else runs that we don't expect.</p>

<p>Let's look at two examples--one where we haven't secured our code, and one where we have.</p>

[Incorrectly Done](https://replit.com/@MrTroyMath/main-Incorrectly-Done#main.py)

[Correctly Done](https://replit.com/@MrTroyMath/main-Correctly-Done#main.py)