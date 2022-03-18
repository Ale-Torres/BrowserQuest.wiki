
<h2>Introduction</h2>
<i>Description of our project</i>



<h2>Code smells</h2>
<i>Description of the code smells and how we identified them</i>
<ol>
<li>
<b>Functions with too many arguments</b>

In the function astar.js, there are multiple functions with too many arguments. Also, the parameters to these functions are vaguely named. 

An example of this is the function diagonalSuccessors in the astar.js file, which implements the AStar pathfinder algorithm. The function declaration is "function diagonalSuccessors($N, $S, $E, $W, N, S, E, W, grid, rows, cols, result, i)". There are multiple functions with these parameters, which are passed as variables to the find algorithm function to implement the different pathfinding algorithms. Another example of this is the function init in server/js/chestarea.js. It has a parameter list of 9 including id, x, y, width, height, cx, cy, items, and world.

This code smell was identified when looking through astar.js. I saw that many functions had around 13 parameters, which is a lot. Furthermore, the names were not very descriptive.
</li>
<li>
<b>Function with high cyclomatic complexity</b>

Several functions are mostly from open source code in the lib folder, which contains high cyclomatic complexity. One such example is the function decode in bison.js

This function has a cyclomatic complexity of 34, over 78 lines. To improve this, code should be broken down into smaller submodules (functions), and any redundancy eliminated.

Another example is found in the previously mentioned file css3-mediaqueries.js with an ominously named function "_40", which has a cyclomatic complexity of 75, which is generally considered unmaintainable.

I used a visual studio code extension to calculate the cyclomatic complexity of different files in the project and used these values.
</li>
<li>
<b>Assignment made within subexpression</b>
In the file require-jquery.js there are a number of functions which make assignments within subexpressions. This is a code smell, as it makes code less readable.

An example of where this occurs, is in the following code snippet:
<code>

    function trimDots(ary) {
        var i, part;
        for (i = 0; (part = ary[i]); i++) {
            if (part === ".") {
                ary.splice(i, 1);
                i -= 1;
            } else if (part === "..") {
                if (i === 1 && (ary[2] === '..' || ary[0] === '..')) {
                    //End of the line. Keep at least one nwon-dot
                    //path segment at the front so it can be mapped
                    //correctly to disk. Otherwise, there is likely
                    //no path mapping for a path starting with '..'.
                    //This can still fail, but catches the most reasonable
                    //uses of ..
                    break;
                } else if (i > 0) {
                    ary.splice(i - 1, 2);
                    i -= 2;
                }
            }
        }
    }
</code>

As can be seen, this function makes an assignment within a for loop. This is not a good practice, as it makes the code less readable. I found this code smell using SonarLint, which also found other similar issues, which would take too much to to refactor, given that no unit testing was already written.

</li>
<li>
<b>OO Abusers: Switch Statements</b>

In the init function for the server js file ws.js, a switch statement is abused there. A switch is used with just one case and a default case. An if/else block or methods would have sufficed here. 
</li>
<li>
<b>Code clones</b>

The file client/js/Updater.js contains type multiple small functions with similar implementation. They are type 3 clones. The code fragment below shows the code smell.
<code>

    else if(c.orientation === Types.Orientations.RIGHT) {
        c.movement.start(this.game.currentTime,
            function(x) {
            c.x = x;
            c.hasMoved();
            },
            function() {
            c.x = c.movement.endValue;
            c.hasMoved();
            c.nextStep();
            },
            c.x + tick,
            c.x + 16,
            c.moveSpeed);
    }
    else if(c.orientation === Types.Orientations.UP) {
        c.movement.start(this.game.currentTime,
            function(y) {
            c.y = y;
            c.hasMoved();
            },
            function() {
            c.y = c.movement.endValue;
            c.hasMoved();
            c.nextStep();
            },
            c.y - tick,
            c.y - 16,
            c.moveSpeed);
    }
</code>

As is seen, the function only changes by changing what value is assigned to what variable and adding a statement. This can be refactored by creating one separate function that can run in all the needed scenarios depending on the parameters used. This code smell was found using SonarCloud. This type of code smell was also found in ws.js, mobs.js, and gametypes.js.
</li>
</ol>

<h2>Testing code</h2>
<i>Describe the coverage of the impacted code and any tests that you needed to add</i>

For all of our tests, we used jest, which is a free unit testing framework.

<ol>
<li>
<b>Code with too many parameters</b>
To test the various functions in astar.js, I encountered some difficulty, due to a lack of experience with javascript. I was unable to run the functions with the testing framework, as they work wrapped in a define statement. The solution was to copy the functions to a new file, test them there, refactor them, retest them and then copy them back to the original file.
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
<b>Solution for function with too many arguments</b>    

To fix this smell we grouped similar variables together in a an array. For example, N, S, E, W appears to represent directions (north, south, east, and west), and because these variables are all related, they can be defined in one array. The information for "grid" and "rows" is actually unnecessary, because they are already present in grid, by analyzing the dimensions of the array.
<code>

    function diagonalSuccessorsFree($NSEW, NSEW, grid, result, i) {
        N = NSEW[0];
        S = NSEW[1];
        E = NSEW[2];
        W = NSEW[3];

        rows = grid.length;
        cols = grid[0].length;

        $N = N > -1;
        $S = S < rows;
        $E = E < cols;
        $W = W > -1;
        if($E) {
            $N && !grid[N][E] && (result[i++] = {x:E, y:N});
            $S && !grid[S][E] && (result[i++] = {x:E, y:S});
        }
        if($W) {
            $N && !grid[N][W] && (result[i++] = {x:W, y:N});
            $S && !grid[S][W] && (result[i++] = {x:W, y:S});
        }
        return result;
    }
</code>
<i>Figure 1: Snipped of the refactored astar.js file</i>
<code>

    function diagonalSuccessors($N, $S, $E, $W, 
    N, S, E, W, grid, cols, rows, result, i) {

        $N = N > -1;
        $S = S < rows;
        $E = E < cols;
        $W = W > -1;
        if($E) {
            $N && !grid[N][E] && (result[i++] = {x:E, y:N});
            $S && !grid[S][E] && (result[i++] = {x:E, y:S});
        }
        if($W) {
            $N && !grid[N][W] && (result[i++] = {x:W, y:N});
            $S && !grid[S][W] && (result[i++] = {x:W, y:S});
        }
        return result;
    }
</code>
<i>Figure 2: The original astar.js file</i>

Below is a table showing code coverage for the astar.js function after refactoring

File      | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s                                                 
----------|---------|----------|---------|---------|-------------------------------------------------------------------                                                                 
 astar.js |   99.06 |    96.82 |     100 |   99.06 | 169
</li>
<li>
<b>Solution for function with high cyclomatic complexity</b>

To fix this code smell, I noticed that it was designed to handle many different kinds of decoding, such as strings, floating point numbers, fixed point numbers, arrays, integers, objects and binary data. There was also an operation performed for every type of data to decode, which was duplicated in the various if-else functions.

The code block below shows the function to handle the operation that is perforemd in various places throughout the if-else statements.
<code>
    
    function _add_decoded_sec(frame, decoding, key=null) {
        if(frame instanceof Array) {
            frame.push(decoding);
        }else{
            frame[key] = decoding;
        }
    }
</code>

Coverage for the decode function unit tests can be shown below
File      | %Stmts | %Branch | %Funcs | %Lines | Uncovered Line #s                                                 
----------|---------|----------|---------|---------|-------                                                        
 bison.js |   87.57 |    78.26 |     100 |   87.03 | 39-40,49-51,63,71-72,82,95-96,105,151-152,178-180,193,255-256,294 

 As can be seen most of the branches in the decode function are covered, but because the functions are so complex, I was unsure what portions of the code were supposed to do, and so did not test those. I did not change those portions of the code though, so this shouldn't matter.

 Furthermore, relevant code slices would not be changed either (meaning those portion of code that are not covered by the unit tests will not have changed behavior).

</li>
<li>
<b>Solution for function with assignment made within subexpression</b>

The solution for this code smell is to remove the assignment within the subexpression. As can be seen from the original vs. refactored code shown below.

<code>

    function trimDots(ary) {
        var i, part;
        for (i = 0; (part = ary[i]); i++) {
</code>
<code>

    for (i = 0; ary[i]; i++) {
        let part = ary[i];
            if (part === ".") {
                ary.splice(i, 1);
                i -= 1;

</code>

The code was tested based on unit tests before and after the refactory, and the function passed all the same tests.

Below is a table showing code coverage for the function
File                          | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
------------------------------|---------|----------|---------|---------|-------------------                         
 trimDots_function_to_test.js |   92.85 |    69.23 |     100 |   92.85 | 26

</li>
<li>
<b>Solution for function with duplicate code.</b>

The solution for this code smell is to implement all the code variants within one function and call the function with variables to change behaviour. The change can be seen in the two code fragments below, showing the original code compared to the refactored code.

<code>

    if(c.orientation === Types.Orientations.LEFT) {
        c.movement.start(this.game.currentTime,
            function(x) {
            c.x = x;
            c.hasMoved();
            },
            function() {
            c.x = c.movement.endValue;
            c.hasMoved();
            c.nextStep();
            },
            c.x - tick,
            c.x - 16,
            c.moveSpeed);
    }
    else if(c.orientation === Types.Orientations.RIGHT) {
        c.movement.start(this.game.currentTime,
            function(x) {
            c.x = x;
            c.hasMoved();
            },
            function() {
            c.x = c.movement.endValue;
            c.hasMoved();
            c.nextStep();
            },
            c.x + tick,
            c.x + 16,
            c.moveSpeed);
    }
    else if(c.orientation === Types.Orientations.UP) {
        c.movement.start(this.game.currentTime,
            function(y) {
            c.y = y;
            c.hasMoved();
            },
            function() {
            c.y = c.movement.endValue;
            c.hasMoved();
            c.nextStep();
            },
            c.y - tick,
            c.y - 16,
            c.moveSpeed);
    }
    else if(c.orientation === Types.Orientations.DOWN) {
        c.movement.start(this.game.currentTime,
            function(y) {
            c.y = y;
            c.hasMoved();
            },
            function() {
            c.y = c.movement.endValue;
            c.hasMoved();
            c.nextStep();
            },
            c.y + tick,
            c.y + 16,
            c.moveSpeed);
    }

</code>
<code>

    updateorstop = function(axis, value, stop){
        if(axis == 0){
            c.x = value;
        } 
        else {
            c.y = value;
        }
        // Run as stop function
        if(stop == 1){
            c.nextStep();
        }
        c.hasMoved();
    }

    if(c.orientation === Types.Orientations.LEFT) {
        c.movement.start(this.game.currentTime,
            updateorstop(0, x, 0),
            updateorstop(0, c.movement.endValue, 1),
            c.x - tick,
            c.x - 16,
            c.moveSpeed);
    }
    else if(c.orientation === Types.Orientations.RIGHT) {
        c.movement.start(this.game.currentTime,
            updateorstop(0, x, 0),
            updateorstop(0, c.movement.endValue, 1),
            c.x + tick,
            c.x + 16,
            c.moveSpeed);
    }
    else if(c.orientation === Types.Orientations.UP) {
        c.movement.start(this.game.currentTime,
            updateorstop(0, y, 0),
            updateorstop(0, c.movement.endValue, 1),
            c.y - tick,
            c.y - 16,
            c.moveSpeed);
    }
    else if(c.orientation === Types.Orientations.DOWN) {
        c.movement.start(this.game.currentTime,
            updateorstop(0, y, 0),
            updateorstop(0, c.movement.endValue, 1),
            c.y + tick,
            c.y + 16,
            c.moveSpeed);
    }
</code>
</li>
</ol>
<h2>Team Work Log</h2>

| Date        | Time          | Members  | Action |
| ------------- |-------------| -----| ---- |
| March 5th      | 3pm | Team | Meeting to discuss Milestone 2 | 
| March 14      | 10am      |   Sam | Looked into potential code smell, wrote a few in the wiki. |
| March 15 | 10am | Sam | Investigated code complexity of different functions identified decode function, looked into how to write unit tests in java script. Wrote unit tests for decode function. Refactored code to reduce cyclomatic complexity. |
| March 16 | 10am | Sam | Created unit tests for astar.js and refactored code to reduce number of variables in function
| March 17 | 5pm | Sam | Created unit tests for trimDots_function_to_test.js and refactored code to reduce number of variables in function
| March 17 | 7pm | Sam | Worked on wiki page to fully update all info about code smells previously worked on.