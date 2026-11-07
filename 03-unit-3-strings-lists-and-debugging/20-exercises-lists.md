# Exercises: Lists

The following actions will teach you how to add, remove, modify and
rearrange list elements.

## Part One: Adding and Removing Items

1. Create a list called ``adding_practice`` with a single entry: ``273.15``.
   Use the ``append`` method to add the following elements to the list one at a
   time. Print the list after each step to confirm the changes.

   a. 42
   
   b. "hello"

2. Use *list concatenation* (https://education.launchcode.org/lchs/chapters/lists/lists-are-like-strings.html#combining-lists) to add these three items to the list all at once: ``[False, -4.6, '87']``.
3. ``append``, ``insert``, ``pop``, and ``remove`` are used to add or remove
   elements from a list. *Bracket notation* can be used to modify any element
   within a list. Starting with the ``cargo_hold`` list write statements to do the following:

   a. Use bracket notation to replace ``'slinky'`` in the list with ``'space
      tether'``. Print the list to confirm the change.
      
   b. Remove the last item from the list with ``pop``. Print the element
      removed and the updated list.
      
   c. Remove the first item from the list with ``pop``. Print the element
      removed and the updated list.
      
   d. ``append`` and ``insert`` require arguments inside the ``()``. Add the
      items ``1138`` and ``'20 meters'`` to the the list---the number at the
      start and the string at the end. Print the updated list to confirm the
      changes.
      
   e. ``remove`` the parrot from the cargo hold, then print the updated list.
   
   f. Use ``format()`` to print the final contents of the list and its length.
      ``"The list ___ contains ___ items."``

<iframe src='https://trinket.io/embed/python/30bbaef64b51?runOption=run' width='100%' height='400' frameborder='0' marginwidth='0' marginheight='0' allowfullscreen></iframe>

## Part Two: Slices & Methods

1. Using the slice syntax ``list_name[start : end]`` you can either insert,
   replace, or remove items from a list. Review the List Slices section if you need a syntax reminder.

    https://education.launchcode.org/lchs/chapters/lists/working-with-lists.html#the-slice-operator

   Use slices to make the following changes to the final ``cargo_hold`` list
   from part 1. Be sure to print the list after each step to confirm your
   work.

   a. Insert the string ``'keys'`` at index 3 without replacing any other
      entries.
      
   b. Remove ``'instruction manual'`` from the list. (Hint: The ``index``
      method is helpful to avoid manually counting an index).
      
   c. Replace the elements at indexes 2 - 4 with the items ``'cat'``,
      ``'book'``, and ``'string cheese'``.

2. Some methods, like ``append`` and ``pop``, alter the original list, while others do not. Use the `supplies_1` and `supplies_2` lists to see if taking a slice or using the reverse and sort methods changes the original list.

   a. Print a slice of the last 3 items from ``supplies_1``. Does slice alter
      the original list? Verify this by printing ``supplies_1`` after taking
      the slice.
      
   b. ``reverse`` the first list, ``sort`` the second, and then print both
      lists. What is the difference between the two methods?
      
   c. Do ``reverse`` or ``sort`` alter the original lists?

<iframe src='https://trinket.io/embed/python/86cb987bada1?runOption=run' width='100%' height='400' frameborder='0' marginwidth='0' marginheight='0' allowfullscreen></iframe>

## Part Three: Split, List, and Join

1. The ``split`` method converts a string into a list, while the ``join``
   method does the opposite.

   a. Try it! Given the string ``phrase = 'In space, no one can hear you code.'``,
      see what happens when you print ``phrase.split()`` vs.
      ``phrase.split('e')`` vs. ``list(phrase)``. What is the purpose of the
      argument inside the ``()``?
      
   b. Given the list ``my_list = ['B', 'n', 'n', 5]``, see what happens when
      you print ``''.join(my_list)`` vs. ``'a'.join(my_list)`` vs.
      ``'_'.join(my_list)``. What is the purpose of the argument inside the
      ``()``?
      
   c. We can take a string with *delimiters* (like commas) and convert it into
      a modifiable list. Try it! Split the string
      ``'water,space suits,food,plasma sword,batteries'`` at each comma,
      alphabetize the list with ``sort``, then combine the elements into a new
      string. Use a hyphen to join the elements together in the string.
      
   d. Do ``split``, ``list``, or ``join`` change the original string/list?

<iframe src='https://trinket.io/embed/python/4385e3b62d8c?runOption=run' width='100%' height='400' frameborder='0' marginwidth='0' marginheight='0' allowfullscreen></iframe>

## Part Four: Multi-dimensional Lists

1. Lists can hold different data types, even other lists! A
   *multi-dimensional list* is one with entries that are also lists.

   a. Define and assign the following lists, which hold the name, chemical
      symbol and mass for different elements:
      
    ```
    element_1 = ['hydrogen', 'H', 1.008]
    element_2 = ['helium', 'He', 4.003]
    element_26 = ['iron', 'Fe', 55.85]
    ```

   b. Define the list ``table``, and use ``table.append(list_name)`` to add each
      of the element lists to it. Print ``table`` to see its structure.
      
   c. Use bracket notation to examine the difference between printing
      ``table[1]`` and ``table[1][1]``. Don't just nod your head! I want to
      HEAR you describe this difference. Go ahead, talk to your screen.
      
   d. Using bracket notation and the ``table`` list, print the mass from
      ``element_1``, the name from ``element_2`` and the symbol from
      ``element_26``.
      
2. **OPTIONAL**: `table` is an example of a *2-dimensional list*. The first "level" contains the element lists, and the second level holds the
  name/symbol/mass values.

  Now create a 3-dimensional list. A good mental model is to think of a filing cabinet.

  a. Define at least four, 1-dimensional lists. Call each one a *folder*. For example:

    ```
    folder_1 = ['page_1', 'page_2', 'page_3', ...]
    ```

  b. Now define at least two, 2-dimensional lists. Call these lists *drawers*. Each element in a drawer is one of the folders. For example:

    ```
    drawer_1 = [folder_1, folder_2]
    ```

  c. Now define one 3-dimensional `cabinet` list. Each element is one of the 2-D drawer lists.

    ```
    cabinet = [drawer_1, drawer_2, ...]
    ```

  d. **Experiment!** Print out one entry from each level in the `cabinet` list.

<iframe src="https://trinket.io/embed/python/8ee8976518bf" width="100%" height="400" frameborder="0" marginwidth="0" marginheight="0" allowfullscreen></iframe>

