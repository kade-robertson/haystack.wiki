Operation | Desription
---|-----------
 + | Adds the top two values on the stack
 - | Subtracts the top value from the second to top value
 * | Multiplies the top two values on the stack
 / | Divides the top value from the second to top value <sup>[1]</sup>
 i | Take input from user
 o | Output as number
 c | Output as character
 d | Duplicate the top value on the stack
 @ | Move the top value to the back of the stack
 [ | Test the top value is greater than second to top value
 ] | Test the top value is less than second to top value
 = | Tests equality between top two values
 , | Discard the top value
 ; | Swap the two top values
 > | Moves right
 < | Moves left
 v | Moves down
 ^ | Moves up
 \ | Reflects the direction of flow.
 / | Reflects the direction of flow. <sup>[1]</sup>
0-9| Pushes the numerical value onto the stack.
 ? | Evaluates the truthiness of the top value of the stack. <sup>[2]</sup>
 " | Surrounds what will become a string, that is pushed to the stack.

<sup>[1]</sup> I am aware of the fact that this operator probably doesn't work since it has been duplicated.

<sup>[2]</sup> If the question marked is moved into horizontally, truthy values follow the path directly above it, and falsy values follow the path directly below it. Similarly, if it is moved into vertically, truthy values follow the path to the right, and falsy values follow the path to the left.