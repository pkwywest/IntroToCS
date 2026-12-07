```python.run
import string
def encode_letter(let:str,shift:int)->str:
    # alpha = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
    alpha = string.ascii_letters
    return alpha[(alpha.find(let)+shift)%52]
def encode_message(message:str, shift:int)->str:
    output = ""
    for char in message:
        output += encode_letter(char, shift)
    return output
```