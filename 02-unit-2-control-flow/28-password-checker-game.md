```
import time, string, random,os
password = ""
for turn in range(2):
    password += random.choice(string.ascii_letters)
print("Memorize this")
print(password)
time.sleep(3)
os.system("cls")


```