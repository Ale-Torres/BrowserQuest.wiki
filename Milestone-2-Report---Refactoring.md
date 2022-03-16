Introduction: description of the chosen project

***

Code smells: describe the identified code smells and how you placed them.

1. Functions with too many arguments

In the function astar.js, there are multiple functions with too many arguments. Also, the parameters to these functions are vaguely named. 

An example of this is the function diagonalSuccessors in the astar.js file, which implements the AStar pathfinder algorithm. The function declaration is "function diagonalSuccessors($N, $S, $E, $W, N, S, E, W, grid, rows, cols, result, i)". There are multiple functions with this many parameters in this file. Another example of this is the function init in server/js/chestarea.js. It has a parameter list of 9 including id, x, y, width, height, cx, cy, items, and world.

A solution to fix this smell would be to group similar variables together in a class or struct. For example, N, S, E, W appears to represent directions (north, south, east, and west), and because these variables are all related, they can be coupled together. Similarly, "rows," "columns," and possibly "grid" are connected enough that we could put these in a single class. (x, y, cx, cy, width, height) all seem to represent co-ordinates and/or measurements and could be package in some sort of measure class.

2. No indentation in client/js/lib/css3-mediaqueries.js

The file css3-mediaqueries.js is a mess. It appears as if indentation was lost, perhaps when code was copied and pasted. At any rate, the lack of indentation is a code smell because indentation improves readability by separating logical blocks and differentiating chunks of code.

To fix this issue, the proper indentation should be added. 

3. High Cyclomatic Complexity in functions

Several functions are mostly from open source code in the lib folder, which contains high cyclomatic complexity. One such example is the function decode in bison.js

This function has a cyclomatic complexity of 34, over 78 lines. To improve this, code should be broken down into smaller submodules (functions), and any redundancy eliminated. 

Another example is found in the previously mentioned file css3-mediaqueries.js with an ominously named function "_40", which has a cyclomatic complexity of 75, which is generally considered unmaintainable.

I used a visual studio code extension to calculate the cyclomatic complexity of different files in the project and used these values. 

4. OO Abusers: Switch Statements
In the init function for the server js file ws.js, a switch statement is abused there. A switch is used with just one case and a default case. An if/else block or methods would have sufficed here.

5. Speculative Generality

There are a lot of unused variables and methods throughout the project. Usually variables that are never called or used for example self in client/js/entity.js or empty function temp in bin/r.js.

6. 
***

Testing code: describe the coverage of the impacted code and any tests that you needed to add

***

Refactoring (include a subsection for each code smell)

***

Refactoring 1: describe the planned refactoring, describe which steps where performed and how (e.g., using the IDE). Use screen shots where appropriate. Describe an assessment of the merit of the result. Demonstrate that the refactoring has not broken the software (run the unit tests)

***

Refactoring 2: …


***
Team Work Log:

Meeting to discuss Milestone 2: March 5th 2022 3pm-

