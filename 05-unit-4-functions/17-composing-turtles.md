```
import turtle
import math

bob = turtle.Turtle()

def draw_isoscles(turt ,side_length):
  turt.forward(side_length)
  turt.left(90)
  turt.forward(side_length)
  turt.left(135)
  turt.forward(side_length*(math.sqrt(2)))
  turt.left(135)

for side in range(5):
  bob.forward(100)
  draw_isoscles(bob,40)
  bob.left(360.0/5)
```