```python.run
present_today = []

done_yet = False

while not done_yet:
  student = input("Please enter your name for attendance: ")
  present_today.append(student)
  
  status = input("Are you done? Enter [y] or [n].")
  if status == "y":
    done_yet = True

present_today.sort()
print("The following students are here:{} ".format(str(present_today)))
```