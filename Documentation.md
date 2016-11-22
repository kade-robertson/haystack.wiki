***This is for the new version of Haystack.***

Operation | Desription
---|-----------
` a `| Push the lowercase alphabet on the stack
` A `| Push the uppercase alphabet on the stack
` b `| Pop, then push the binary representation of the number
` B `| Pop, then push the integer representation of the binary string
` c `| Cast to char and then print
` C `| Cast to char and then print followed by a newline
` d `| Duplicate the top value on the stack
` D `| Pop 2, then divide the two values and push
` e `| Pop, then push the enumeration of the string or list
` E `| Pop, then push the denumeration of the list of pairs
` f `| Pop, then push the factorial of the number.
` F `| Pop, then push the nth Fibonacci number (0th is 0, 1st is 1)
` i `| Take input from user
` I `| Take raw input from user
` l `| Pop 2, then do a less-than comparison and push
` L `| Pop 2, then do a greater-than comparison and push
` m `| Pop, then take the minimum of the top list/string and push
` M `| Pop, then take the maximum of the top list/string and push
` n `| Pop, then round to the nearest integer and push
` N `| Pop, then truncate decimal points and push
` o `| Output the top of the stack
` O `| Output the top of the stack followed by a newline
` r `| Pop, then push the range `(1, n)`
` R `| Pop, then push the range `[1, n]`
` z `| Pop 2, then push the zipped list of the two lists
` Z `| Pop 2, then push the zipped list of the two lists, padding to longest
` + `| Pop 2, then push a + b
` - `| Pop 2, then push a - b
` * `| Pop 2, then push a * b
` @ `| Move the top value to the back of the stack
` = `| Pop 2, then push a == b
` % `| Pop 2, then push a % b
` ~ `| Pop, then push sqrt(a)
` , `| Discard the top value
` ; `| Swap the two top values
` > `| Moves right
` < `| Moves left
` v `| Moves down
` ^ `| Moves up
` \ `| Reflects the direction of flow.
` / `| Reflects the direction of flow.
`0-9`| Reads a numerical string that ends at the first non-numeric character, and pushes to stack.
` ? `| Evaluates the truthiness of the top value of the stack. <sup>[1]</sup>
` " `| Surrounds what will become a string, that is pushed to the stack.

<sup>[1]</sup> If the question marked is moved into, the condition decides where it goes next. It will continue in the current direction if the condition is true, if it is false it will change direction as follows: 

`right --> down, left --> up, down --> right, up --> left`.