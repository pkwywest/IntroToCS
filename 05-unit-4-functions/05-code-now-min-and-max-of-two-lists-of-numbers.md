Write a function that takes two lists (a\_list and b\_list) and returns a string which identifies the smallest number and the largest number in _either_ list.

```python.run
def analyze_lists(a_list, b_list):
    small_num = 0
    big_num = 0
    ##Probably put some code here
    statement = "The smallest number is {} and the largest number is {}.".format(small_num, big_num)
    return statement

fib_list = [1,1,2,3,5,8]
prime_list = [2,3,5,7,11]
print("Expected:\nThe smallest number is 1 and the largest number is 11.")
print(analyze_lists(fib_list, prime_list))



##After fixing the above, test with the following:-->
#long_list = [128, 40, 119, 140, 30, 44, 41, 17, 72, 146, 33, 106, 87, 23, 131, 83, 90, 61, 50, 126, 8, 139, 121, 93, 52, 99, 105, 139, 69, 129, 5, 95, 62, 123, 76, 20, 64, 17, 6, 54, 3, 115, 13, 60, 43, 29, 27, 79, 111, 114, 135, 137, 12, 86, 64, 119, 38, 54, 150, 110, 142, 19, 65, 118, 115, 136, 71, 102, 91, 31, 31, 56, 25, 105, 44, 57, 69, 48, 127, 88, 138, 35, 19, 85, 102, 134, 20, 110, 136, 142, 139, 8, 69, 34, 33, 67, 149, 99, 23, 114, 7, 147, 12, 66, 10, 7, 101, 64, 130, 113, 4, 4, 65, 2, 84, 57, 24, 140, 103, 18, 14, 115, 27, 59, 50, 12, 127, 104, 119, 53, 6, 148, 96, 10, 127, 109, 117, 24, 28, 76, 100, 63, 143, 8, 150, 70, 149, 120, 94, 118, 70]-->
#another_list =  [24, 26, 46, 66, 89, 134, 19, 78, 28, 44, 82, 111, 72, 83, 16, 93, 9, 23, 112, 35, 27, 81, 101, 50, 141, 42, 9, 118, 127, 10, 12, 95, 10, 130, 3, 87, 93, 148, 119, 31, 48, 140, 8, 31, 65, 120, 91, 9, 5, 14, 26, 64, 58, 101, 148, 116, 44, 53, 106, 99, 99, 117, 64, 86, 143, 98, 7, 131, 113, 110, 37, 7, 102, 125, 75, 66, 83, 122, 100, 44, 37, 10, 67, 27, 115, 56, 13, 94, 133, 34, 30, 73, 9, 81, 99, 44, 129, 41, 62, 149, 62, 114, 98, 48, 57, 114, 5, 2, 68, 147, 59, 38, 100, 88, 67, 53, 41, 38, 8, 61, 31, 146, 100, 63, 29, 42, 112, 97, 95, 31, 137, 101, 134, 134, 95, 122, 13, 59, 142, 143, 114, 143, 117, 122, 45, 90, 137, 11, 81, 106, 97] -->
  
```
Running the above code should result in printing the statement below:
<blockquote>The smallest number is 1 and the largest number is 11</blockquote>.