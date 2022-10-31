# Data Validation Functions
**This assumes data is string!!!**
* Data validation is always True or False.
* isalpha() - Checks if data consists only of letters, with no spaces
* isalnum() - Checks if data consists only of letters OR numbers, no spaces
* isdecimal() - The data string consists of integers with no letters or spaces
* isspace() - The data consists only of spaces, tabs, and new lines. It is NOT EMPTY even though it may appear to be
* istitle() - Checks to see if first letter of each word is uppercase and all letters following are lowercase

### Sample Simple Validation Code
![image](https://user-images.githubusercontent.com/112715413/198346698-913aaf44-be99-458e-957f-b7323a7c1749.png)

# Traceback and Error Handling with User Data
## Try and Except codes
Try runs the code. If it runs successfully, it ignores 'except' and continues with the program. If there is an error, it runs the 'except' code without giving a traceback error. This gives much better control, since a traceback would exit out of the program. You could technically nest try and except statements.

![image](https://user-images.githubusercontent.com/112715413/199053064-4a8887d1-6a79-4827-9423-c2ad094c5c01.png)


