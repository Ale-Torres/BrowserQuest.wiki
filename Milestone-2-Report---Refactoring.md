
<h2>Introduction</h2>
<i>Description of our project</i>



<h2>Code smells</h2>
<i>Description of the code smells and how we identified them</i>
<ol>
<li>
    <b>Functions with too many arguments</b>
    
    In the function astar.js, there are multiple functions with too many arguments. Also, the parameters to these functions are vaguely named. 
    
    An example of this is the function diagonalSuccessors in the astar.js file, which implements the AStar pathfinder algorithm. The function declaration is "function diagonalSuccessors($N, $S, $E, $W, N, S, E, W, grid, rows, cols, result, i)". There are multiple functions with these parameters, which are passed as variables to the find algorithm function to implement the different pathfinding algorithms. Another example of this is the function init in server/js/chestarea.js. It has a parameter list of 9 including id, x, y, width, height, cx, cy, items, and world.
</li>
<li>
    <b>Function with high cyclomatic complexity</b>
    
    Several functions are mostly from open source code in the lib folder, which contains high cyclomatic complexity. One such example is the function decode in bison.js
    
    This function has a cyclomatic complexity of 34, over 78 lines. To improve this, code should be broken down into smaller submodules (functions), and any redundancy eliminated. 
    
    Another example is found in the previously mentioned file css3-mediaqueries.js with an ominously named function "_40", which has a cyclomatic complexity of 75, which is generally considered unmaintainable.
    I used a visual studio code extension to calculate the cyclomatic complexity of different files in the project and used these values.
</li>
<li>
    <b>OO Abusers: Switch Statements</b>
    
    In the init function for the server js file ws.js, a switch statement is abused there. A switch is used with just one case and a default case. An if/else block or methods would have sufficed here.
</li>
<li>
    <b>Speculative Generality</b>

    There are a lot of unused variables and methods throughout the project. Usually variables that are never called or used for example self in client/js/entity.js or empty function temp in bin/r.js.
</li>
</ol>

<h2>Testing code</h2>
<i>Describe the coverage of the impacted code and any tests that you needed to add</i>

<ol>
<li>
<b>Decode function</b>
    
    The decode function, which I will focus on solving does not have very many dependencies. It is a very complicated function though (hence the high cyclomatic complexity), so many tests will need to be added to cover every part of the function and make sure no breaking changes are added.
</li>
</ol>

<h2>Refactoring</h2>
<i>(include a subsection for each code smell)</i>
<i>Describe the planned refactoring, describe which steps where performed and how (e.g., using the IDE). Use screen shots where appropriate. Describe an assessment of the merit of the result. Demonstrate that the refactoring has not broken the software (run the unit tests)</i>

<ol>
<li>
<bl>Solution for function with too many arguments</bl>

    aA solution to fix this smell would be to group similar variables together in a class or struct. For example, N, S, E, W appears to represent directions (north, south, east, and west), and because these variables are all related, they can be coupled together. Similarly, "rows," "columns," and possibly "grid" are connected enough that we could put these in a single class. (x, y, cx, cy, width, height) all seem to represent co-ordinates and/or measurements and could be package in some sort of measure class.
</li>
</ol>

<h2>Team Work Log</h2>
<
Meeting to discuss Milestone 2: March 5th 2022 3pm-

| Date | Time | Members | Action |
|:-----|:-----|:-------|:-------|
| March 5th | 3pm- | Team | Meeting to discuss Milestone 2 |
| March 14 | 3pm | Sam | Looked into potential code smell, wrote a few in the wiki.
| March 15 | 10am | Sam | Investigated code complexity of different functions identified decode function, looked into how to write unit tests in java script. Wrote unit tests for decode function. Refactored code to reduce cyclomatic complexity.


