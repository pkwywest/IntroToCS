```python.run

user_grade = int(input("What percent did you score?"))
output = ""
output += "You entered {}. \n".format(user_grade)

if (user_grade>=90):
   output += "You earned an A"
elif (user_grade>=80):
   output+= "You earned a B"
elif (user_grade>=70):
    output+="You earned a C"
elif (user_grade>=60):
   output+="You earned a D"
else:
    output+="You earned an F"

if (user_grade>=60 and user_grade%10>7):
    output+="+"
if (user_grade>=60 and user_grade%10<3):
    output+="-"

print(output)
```