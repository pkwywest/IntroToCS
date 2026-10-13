## Part C: Chained Conditionals

*Use this editor in this section for BOTH part C and part D.*

1. For ``if/elif/else`` statements, the *order* of the checks is important. The following code should determine if a number is divisible by 2, 3, both or neither, but as written it does not behave as we want. Rearrange the order of the ``if``, ``elif``, and ``else`` code blocks as needed to give the desired results.

    ```python
    num = 6 # Try the values 10, 15, and 7 as well.
    
    if num%2 == 0:
        print(num, "is divisible by 2.")
    elif num%3 == 0:
        print(num, "is divisible by 3.")
    elif num%2 == 0 and num%3 == 0:
        print(num, "is divisible by 2 and 3.")
    else:
        print(num, "is NOT divisible by 2 or 3.")
    ```

   For ``num = 6``, the output should be ``'6 is divisible by 2 and 3.'``

1. Given the score on an exam, use a chained conditional to assign it the proper letter grade. Assume a standard 10-point range for each letter (A = 100 - 90, B = 89 - 80, C = 79 - 70, etc.). Print the results as ``___% = ___``. Fill in the first blank with the score and the second blank with the letter grade.
1. Write code to help you pick an activity based on the current weather.
   Consider two variables, one for temperature (``hot`` or ``cold``) and one for how wet it is (``rainy`` or ``dry``). If the weather is hot and rainy, your code should tell you to watch Netflix. For hot and dry conditions, it should tell you to go swimming. If cold and rainy, it should tell you to get under a blanket and read. If it is cold and dry, it should tell you to hang out with a friend.



## Part D: Nested Conditionals

4. Ask the user for their lunch selection - ``burger`` or ``salad``. If they choose ``salad``, ask them for a dressing option (``ranch`` or ``italian``). If they choose ``burger`` ask them if they want cheese (``yes`` or ``no``). Print out their final order.
1. Each option has a different price. Add a ``cost`` variable to your code and calculate the bill for the lunch order. Include this in the print statement.
1. Assume you want to add a drink question for the customer. Where would be the BEST place to ask this question? EXPLAIN your reasoning for your choice.

   - Inside the nested statements before the cheese/dressing questions.
   - Inside the nested statements after the cheese/dressing question.
   - As a separate conditional outside of the nested statements.


