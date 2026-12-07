####Challenge####
Given a 0-indexed string <code>word</code> and a character <code>ch</code>, reverse the segment of <code>word</code> that starts at index 0 and ends at the index of the first occurrence of <code>ch</code> (inclusive). If the character <code>ch</code> does not exist in <code>word</code>, do nothing.

For example, if <code>word = "abcdefd"</code> and <code>ch = "d"</code>, then you should reverse the segment that starts at 0 and ends at 3 (inclusive). The resulting string will be <code>"dcbaefd"</code>.
Return the resulting string.

 

#####Example 1:#####

**Input**: <code>word = "abcdefd", ch = "d"</code>  
**Output**: <code>"dcbaefd"</code>  
**Explanation**: The first occurrence of <code>"d"</code> is at index 3. 
Reverse the part of word from 0 to 3 (inclusive), the resulting string is <code>"dcbaefd"</code>.

#####Example 2:#####

**Input**: <code>word = "xyxzxe", ch = "z"</code>  
**Output**: <code>"zxyxxe"</code>  
**Explanation**: The first and only occurrence of <code>"z"</code> is at index 3.
Reverse the part of word from 0 to 3 (inclusive), the resulting string is <code>"zxyxxe"</code>.

#####Example 3:#####

**Input**: <code>word = "abcd", ch = "z"</code>  
**Output**: <code>"abcd"</code>  
**Explanation**: <code>"z"</code> does not exist in word.
You should not do any reverse operation, the resulting string is <code>"abcd"</code>.