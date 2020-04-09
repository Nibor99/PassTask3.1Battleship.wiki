> > # The following Coding Standard will be used in the team code development:
## Naming Convention
* Use the meaningful name for the function or variable.

## Commenting Conventions
Comment can be used to explain the use of the function to make sure the code can be more understandable:
* write a comment about how the class work at begging.
* write a comment about how will the function work on the top of the function.
* write a comment for the variable about what is it.
*  Exp: 
1. //summary: .... 
2. //Uname returns the value of the name of the user.

## Layout Conventions
The good layout uses formatting to emphasize the structure of code and to make the code easier to read:
* Use 4 spaces for tabs.
* There should be a space before and after a binary operator.
* Add at least one blank line between method definitions and property definitions.
* Write only one statement per line.

## Language Guideline
###  String Data Type
* Use string interpolation to concatenate short strings, as shown in the following code.
``// String interpolation:
``Console.WriteLine($"Hello, {name}! Today is {date.DayOfWeek}, it's {date:HH:mm} now.");

### Implicitly Typed Local Variables
* Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important.

``// When the type of a variable is clear from the context, use var 
``// in the declaration.
``var var1 = "This is clearly a string.";\n
``var var2 = 27;\n
``var var3 = Convert.ToInt32(Console.ReadLine());\n


* Do not use var when the type is not apparent from the right side of the assignment.

``// When the type of a variable is not clear from the context, use an
``// explicit type.
``int var4 = ExampleClass.ResultSoFar();

* Do not rely on the variable name to specify the type of the variable.

``// Naming the following variable inputInt is misleading. 
``// It is a string.
``var inputInt = Console.ReadLine();
``Console.WriteLine(inputInt);

* Avoid the use of var in place of dynamic