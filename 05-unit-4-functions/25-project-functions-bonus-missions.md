# Project: Functions (cont.)

## Bonus Missions

1. Define a function with one parameter, which will be a string. The function
   must do the following:

   a. Have a clear, descriptive name like ``fun_phrase``.
   
   b. Take only the *last* character from strings with lengths of 3 or less.
   
   c. Take only the *first 3* characters from strings with lengths larger
      than 3.
      
   d. Use ``.format()`` to return the phrase ``We put the '___' in '___'.``
      Fill the first blank with the modified string, and fill the second blank
      with the original string.

2. Now test your function:

   f. Outside of the function, define a variable and assign it a string value
      (e.g. ``'Functions rock!'``).
      
   g. Call your function and print the returned phrase.

2. The area of a rectangle is equal to its *length x width*.

   a. Define a function with the required parameters to calculate the area of a
      rectangle.
      
   b. The function should *return* the area, NOT print it.
   
   c. Call your area function by passing in two arguments---the length and
      width.
      
   d. If only one argument is passed to the function, then the shape is a
      square. Modify your code to deal with this case.
      
   e. Use the returned value to print, ``The area is ____ cm^2.``

**Tip**:

Use these test cases.
```
a. length = 2, width = 4 (area = 8)
b. length = 14.2, width = 7.6 (area = 107.92)
c. length = 20 (area = 400)
```