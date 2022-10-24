# Data Types
There are several data types in Python, including strings, integers, floats, and Booleans. Each have their own rules and usages.
## Strings
* Strings hold text character.
* They are always enclosed within quotation marks.
* Strings can be added together with a '+' sign: `"The cat's name is " + "Leo"`
* Other data types can be added to strings, but they must first be converted into strings as well: `"The number of cookies is " + str(3)`
### Useful String Functions
* `string.upper()` - Capitalizes every character of the string 
* `string.lower()` - Makes the entire string lowercase
* `string.title()` - Capitalizes the first letter of each word in the string
* `string.count(value to search for)` - Counts the number of times a specified value appears
* `string.find(value to search for)` - Finds the first occurrence of the value
* `string.replace(old value, new value)` - Replaces the specified value with a new value
## Integers and Floats
* Integers are whole numbers
* Floats are decimal numbers
* Both can be used to perform mathematical operations: `4 + 7.5`
### Mathematical Operations
* Addition: `3 + 3` -> 6
* Subtraction: `3 - 3` -> 0 
* Multiplication: `3 * 3` -> 9 
* Exponents: `3 ** 2` -> 9 
* Division: `9 / 3` -> 3 
* Remainder or Modulus `8 % 3` -> 2
* Floored Quotient - `10 // 3` -> 1

Floored quotient is the number that can be divided into when doing remainders. Ex. 10/3 -> 3 with a remainder of one. The floored quotient would be the 3.
### Comparisons
* `3 > 2` - Greater than
* `3 < 4` - Less Than
* `3 >= 2` - Greater than or equal to
* `3 <= 4` - Less than or equal to
* `3 == 3` - Equal to
* `3 != 5` - Not equal to
## Boolean Data
* Booleans can represent any data that has only two options, such as true or false. 
* In Python, 1 and True are synonymous, as are 0 and False
* Booleans can be used in conditional logic statements 
* When evaluating Boolean values, it is true if both return True. Otherwise it returns false
* Boolean data is often used in If statements or in loops