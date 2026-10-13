To use this, you first need to install gtts and playsound.
####In the Shell:
```
pip install gtts
pip install playsound
```
####In your code
```
from gtts import *
from playsound import *
def playText(myString):
    tts = gTTS(myString)
    tts.save('hello.mp3')
    playsound('hello.mp3')
    print(myString)
```
The <code> print(myString)</code> is only necessary if you want to print and say (tts) the same thing at the same time.

This will repeatedly save and overwrite a file called <code>hello.mp3</code>, so you may wish to delete that at some point.

If <code>pip install playsound</code> doesn't work, you can download the module here: 

<a href = "https://github.com/TaylorSMarks/playsound">Playsound Module on Github</a>