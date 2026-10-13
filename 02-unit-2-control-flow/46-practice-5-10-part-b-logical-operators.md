## Part B: Logical Operators

Here a link to the instructions if you want to read them in the book [LCHS Textbook](https://education.launchcode.org/lchs/chapters/booleans-and-conditionals/exercises.html#part-b-logical-operators)

Use the logical ``and``, ``or``, and ``not`` operators in the following
exercises.

1. Given an integer, check to see if the number is even and divisible by 5. Print an appropriate message depending on the result.
1. Given a string, print, ``"___ is a really long word!"`` if the string is
   longer than 9 characters and does NOT contain a space. Otherwise, print,
   ``"___ is either short, or it contains multiple words."`` Fill in the blank
   with the original string.
1. Refactor the following code to check if ``letter`` is NOT in the string
   ``'BCDFGHJKLMNPQRSTVWXYZ'`` or is a lowercase vowel. How does making this
   change affect the ``if/else`` code blocks?

    ```python
      letter = 'A'
      cap_consonants = 'BCDFGHJKLMNPQRSTVWXYZ'
      vowels = 'aeiou'

      if letter in cap_consonants or letter in vowels:
         print("'{0}' is either a lowercase vowel OR a capital consonant".format(letter))
      else:
         print("Pick a capital consonant or a lowercase vowel")
    ```

1. If ``num = 5``, indicate whether each of following expressions returns ``True`` or ``False``.

    ```python
    num >= 0 and num*2 <= 50 and num%2 == 0
    num >= 0 or num*2 <= 50 or num%2 == 0
    num >= 0 and num*2 <= 50 or num%2 == 0
    num >= 0 or num*2 <= 50 and num%2 == 0
    not num < 0 and num%3 != 0
    not (num%3 == 0 or num*4 >= 20)
    ```
