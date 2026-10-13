You and your friend are trying to get a table at a restaurant. 

The first parameter, "you", is the stylishness of your clothes, in the range 0..10, and "friend" is the stylishness of your friend's clothes. 

The result getting the table is encoded as an int value with 0=no, 1=maybe, 2=yes. 

If either of you is very stylish, 8 or more, then the result is 2 (yes). With the exception that if either of you has style of 2 or less, then the result is 0 (no). Otherwise the result is 1 (maybe).

date_fashion(you,friend)  
date_fashion(5, 10) → 2  
date_fashion(5, 2) → 0    
date_fashion(5, 5) → 1