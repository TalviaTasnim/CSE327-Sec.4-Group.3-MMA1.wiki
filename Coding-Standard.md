## Prepared By: Talvia Tasnim Prante - 1711206042

# Coding Standards: (Python)

## Naming Conventions:

### Variable Name:


Variable name should in lower case. 

For multiple word variable the should in like this:

Example: 

cartItem

productId

for Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use general naming convention).

Examples:

 is_student = True

### Constants Name:

Constants are usually defined on a module level and written in all capital letters with underscores separating words.


Examples:

MAX_OVERFLOW

TOTAL


### Method Name:

Method name should in lower case. For multiple word variable the should like this:

Example:

def updateItem():

….print("Hello from a function")


### Package and Module Names:

Package or module name should in lower case and short. For multiple word variable the should in like this:

Class Name:

Example:

class myclass:

….x = 5

### Exception Names:

Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).


Indentation:

Use 4 spaces per indentation level.


Example:

if (this_is_one_thing and

….that_is_another_thing):

….do_something()