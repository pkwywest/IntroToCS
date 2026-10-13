# Exercises: Booleans and Conditionals

## Part A: Basic Selection

### ``if`` Only

Prompt the user to enter a word and store the result in ``user_entry``:

```python
user_entry = input('Enter a word: ')
```

i. Use a conditional to check the length of the word. If longer than 5
   characters, print, ``"___ is longer than 5 characters."`` Otherwise, print
   nothing. (Note: Fill in the blank with the value of ``user_entry``).



### Binary Selection

Prompt the user to enter a number:

```python
num_entry = int(input('Enter a number larger than 100: '))
```

2. Check if ``num_entry`` is 100 or larger. If so, print, ``"Valid entry!"`` Else print, ``"Number too small."``

3. The ``in`` keyword can be used as another comparison operator.

    **Example**
    
    ```python
    1 print('ana' in 'banana')
    2 print('z' in 'apple')
    ```
    
    **Console Output**
    ```
    True
    False
    ```

    The string ``ana`` is present within ``banana``, while there is no
    ``z`` character within ``apple``.

   Prompt the user to enter a lowercase letter. Use the ``in`` operator to
   check if the letter is a vowel (e.g. in the string ``aeiou``). If so, print,
   ``"___ is a vowel."`` Else, print, ``"___ is NOT a vowel."``
4. What happens if the user enters a capital letter instead of lowercase?
   Refactor your code for problem 3 so that it works for both capital and
   lowercase vowels!