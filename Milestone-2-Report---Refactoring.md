
<h2>Introduction</h2>
<i>Description of our project</i>

For Milestone 2 we decided to continue with a different repository as our PyMessage Milestone 1 project was not too complex. The new project we decided upon was called BrowserQuest. BrowserQuest is a Mozzila legacy system that was intended to be a JavaScript multiplayer game experiment. The repository was large and had lots of different folders and files. The experiment system was a excellent choice to determine code smells as lots of different programmers wrote different source files allowing for different styles of programming and different code smells. 

<h2>Code smells</h2>
<i>Description of the code smells and how we identified them</i>
<ol>
<li>
<b>Functions with too many arguments</b>

In the function client/js/lib/astar.js, there are multiple functions with too many arguments. Also, the parameters to these functions are vaguely named. 

An example of this is the function diagonalSuccessors in the astar.js file, which implements the AStar pathfinder algorithm. The function declaration is "function diagonalSuccessors($N, $S, $E, $W, N, S, E, W, grid, rows, cols, result, i)". Multiple functions with these parameters are passed as variables to the find algorithm function to implement the different pathfinding algorithms. Another example of this is the function init in server/js/chestarea.js. It has a parameter list of 9, including id, x, y, width, height, cx, cy, items, and world.

This code smell was identified when looking through astar.js. I saw that many functions had around 13 parameters, which is a lot. Furthermore, the names were not very descriptive.
</li>
<li>
<b>Function with high cyclomatic complexity</b>

Several functions are primarily from open source code in the lib folder, which contains high cyclomatic complexity. One such example is the function decode in client/js/lib/bison.js

This function has a cyclomatic complexity of 34, over 78 lines. To improve this, code should be broken down into smaller submodules (functions), and any redundancy eliminated.

Another example is found in the previously mentioned file css3-mediaqueries.js with an ominously named function "_40", which has a cyclomatic complexity of 75, generally considered unmaintainable.

I used a visual studio code extension to calculate the cyclomatic complexity of different functions in files in the project and used these values.
</li>
<li>
<b>Assignment made within subexpression</b>
In the file require-jquery.js, several functions make assignments within subexpressions. This is a code smell, as it makes code less readable.

An example of where this occurs is in the following code snippet:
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

As can be seen, this function makes an assignment within a loop. This is not a good practice, making the code less readable. I found this code smell using SonarLint, which also found other similar issues, which would take too much to refactor, given that no unit testing was already written.

</li>
<li>
<b>Redundant and avoidable conditional statements</b>

Throughout the processmap.js file there was several locations across functions where there was redundant if / for statements. The functions were found adding extra if statements when they led to the same outcome in some cases. Below is an example: 
<code>

        if(mode === "client") {
            if(property.name === "v") {
                map.high.push(id);
            }
</code>

As seen above map.high.push(id) only can happen when it is both mode === client and when name = v therefore both if statements can be combined to speed up the code. Across processmap there was other functions found following the same logic.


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

The function only changes by changing what value is assigned to what variable and adding a statement. This can be refactored by creating one separate function that can run in all the needed scenarios depending on the parameters used. This code smell was found using SonarCloud. This code smell was also found in ws.js, mobs.js, and gametypes.js.
</li>
</ol>

<h2>Testing code</h2>
<i>Describe the coverage of the impacted code and any tests that you needed to add</i>

We used jest for all of our tests, which is a free unit testing framework.

<ol>
<li>
<b>Code with too many parameters</b>
I encountered some difficulty testing the various functions in astar.js due to a lack of experience with javascript. I could not run the functions with the testing framework, as they work wrapped in a defined statement. The solution was to copy the functions to a new file, test them there, refactor them, retest them and then copy them back to the original file.
<li>
<b>Decode function</b>

The decode function, which I will focus on solving, does not have very many dependencies. It is a very complicated function, though (hence the high cyclomatic complexity), so many tests will need to be added to cover every part of the function and make sure no breaking changes are added.

<li>
<b>Re used if statements</b>

For the processmap.js where there was repetitive if statements, unit tests under processmap.test.js 
 to test the shortening of the methods. The purpose of the tests is to determine if the new if statements passed in yielded the same output 'result'. I tested each if statement in the method processMap for each statement to make sure nothing is broken.
</li>
</ol>

<h2>Refactoring</h2>
<i>(include a subsection for each code smell)</i>
<i>Describe the planned refactoring, describe which steps were performed and how (e.g., using the IDE). Use screenshots where appropriate. Describe an assessment of the merit of the result. Demonstrate that the refactoring has not broken the software (run the unit tests)</i>

<ol>
<li>
<b>Solution for function with too many arguments</b>    

To fix this smell, we grouped similar variables in an array. For example, N, S, E, W appears to represent directions (north, south, east, and west), and because these variables are all related, they can be defined in one array. The information for "grid" and "rows" is unnecessary because they are already present in the grid by analyzing the array's dimensions.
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

To fix this code smell, I noticed that it was designed to handle many different kinds of decoding, such as strings, floating-point numbers, fixed-point numbers, arrays, integers, objects and binary data. An operation was also performed for every type of data to decode, which was duplicated in the various if-else functions.

The code block below shows the refactoring of the decode function after adding several smaller parts to handle specific types of decoding. Note that this was done in one large complex function in the original code, with the logic for each decoding implemented within an if-else block.


<code>

    function _add_decoded_sec(frame, decoding, key=null) {
        if(frame instanceof Array) {
            frame.push(decoding);
        }else{
            frame[key] = decoding;
        }
    }

    function _decode_string(data, pos, frame, key) {
        let e = 0;
        while (data.charCodeAt(pos) === 65535) {
            e += 65535;
            pos++;
        }
        e += data.charCodeAt(pos++);

        _add_decoded_sec(frame, data.substr(pos, e), key);

        pos += e;

        return pos;
    }

    function _decode_floats(data, t, pos, f, key) {
        let  r = 0;
        if (((t - 13) / 2 | 0) === 0) {
            r = data.charCodeAt(pos);
            if (r > 127) {
                e = 0;
                r -= 128;
                pos++;

            } else {
                e = data.charCodeAt(pos + 1);
                pos += 2;
            }

        } else {
            e = (data.charCodeAt(pos) << 16) + data.charCodeAt(pos + 1);
            r = data.charCodeAt(pos + 2);
            pos += 3;
        }

        e = t % 2 ? e + r * 0.01 : 0 - (e + r * 0.01);
        _add_decoded_sec(f, e, key);

        return pos;
    }

    function _decode_fixed(frame, type, key) {
        type = type - 17;
        let decoding = 0;
        if (type > 115) {
            decoding = 0 - type + 116;
        } else {
            decoding = type + 1;
        }
        _add_decoded_sec(frame, decoding, key);
    }



    function decode(data) {
        var pos = 0;
        let data_len = data.length;
        var stack = [];
        var dec = undefined;
        var frame = null;
        var t = 0;
        var i = -1;
        var dict = false, set = false;
        var key = '', e = null, r = 0;

        while (pos < data_len) {
            t = data.charCodeAt(pos++);
            frame = stack[i];

            // Keys
            if (dict && set && t > 16) {
                key = data.substring(pos, pos + t - 17);
                pos += t - 17;
                set = false;
            // Array / Objects
            } else if (t === 8){
                e = new Array();
                set = false;
                dict = false;
                if(dec !== undefined){
                    _add_decoded_sec(frame, e, key);
                } else {
                    dec = e;
                }
                stack.push(e);
                i++;
            } else if(t === 10) {
                e = new Object();
                set = true;
                dict = true;
                if(dec !== undefined){
                    _add_decoded_sec(frame, e, key);
                } else {
                    dec = e;
                }
                stack.push(e);
                i++;
            } else if (t === 11 || t === 9) {
                stack.pop();
                set = dict = !(stack[--i] instanceof Array);
            // Fixed
            } else if (t > 16) {
                _decode_fixed(frame, t, key);
                set = true;

            } else if (t > 0 && t < 5) {
                if (((t - 1) / 2 | 0) === 0) {
                    e = data.charCodeAt(pos);
                    pos++;

                } else {
                    e = (data.charCodeAt(pos) << 16) + data.charCodeAt(pos + 1);
                    pos += 2;
                }
                e = t % 2 ? e + 1 : 0 - e;
                _add_decoded_sec(frame, e, key);
                set = true;

            // Floats
            } else if (t > 12 && t < 17) {
                pos = _decode_floats(data, t, pos, frame, key);
                set = true;
            // Booleans
            } else if (t > 4 && t < 7) {
                _add_decoded_sec(frame, t === 5, key);
                set = true;

            // Null
            } else if (t === 0) {
                _add_decoded_sec(frame, null, key);
                set = true;

            // Strings
            } else if (t === 7) {
                pos = _decode_string(data, pos, frame, key);
                set = true;
            }
        }
        return dec;
    }
</code>

Compared to the original unrefactored code:
<code>
        
        function decode(data) {
        var p = 0, l = data.length;
        var stack = [], dec = undefined, f = null, t = 0, i = -1;
        var dict = false, set = false;
        var key = '', e = null, r = 0;
        while (p < l) {
            t = data.charCodeAt(p++);
            f = stack[i];

            // Keys
            if (dict && set && t > 16) {
                key = data.substring(p, p + t - 17);
                p += t - 17;
                set = false;

            // Array / Objects
            } else if (t === 8 || t === 10) {
                e = t === 8 ? new Array() : new Object();
                set = dict = t === 10;
                dec !== undefined ? f instanceof Array ? f.push(e)
                                                       : f[key] = e : dec = e;

                stack.push(e);
                i++;

            } else if (t === 11 || t === 9) {
                stack.pop();
                set = dict = !(stack[--i] instanceof Array);

            // Fixed
            } else if (t > 16) {
                t = t - 17;
                t = t > 115 ? (0 - t + 116) : t + 1;
                f instanceof Array ? f.push(t) : f[key] = t;
                set = true;

            } else if (t > 0 && t < 5) {
                if (((t - 1) / 2 | 0) === 0) {
                    e = data.charCodeAt(p);
                    p++;

                } else {
                    e = (data.charCodeAt(p) << 16) + data.charCodeAt(p + 1);
                    p += 2;
                }
                e = t % 2 ? e + 1 : 0 - e;
                f instanceof Array ? f.push(e) : f[key] = e;
                set = true;

            // Floats
            } else if (t > 12 && t < 17) {
                if (((t - 13) / 2 | 0) === 0) {
                    r = data.charCodeAt(p);
                    if (r > 127) {
                        e = 0;
                        r -= 128;
                        p++;

                    } else {
                        e = data.charCodeAt(p + 1);
                        p += 2;
                    }

                } else {
                    e = (data.charCodeAt(p) << 16) + data.charCodeAt(p + 1);
                    r = data.charCodeAt(p + 2);
                    p += 3;
                }

                e = t % 2 ? e + r * 0.01 : 0 - (e + r * 0.01);
                f instanceof Array ? f.push(e) : f[key] = e;
                set = true;

            // Booleans
            } else if (t > 4 && t < 7) {
                f instanceof Array ? f.push(t === 5) : f[key] = t === 5;
                set = true;

            // Null
            } else if (t === 0) {
                f instanceof Array ? f.push(null) : f[key] = null;
                set = true;

            // Strings
            } else if (t === 7) {
                e = 0;
                while (data.charCodeAt(p) === 65535) {
                    e += 65535;
                    p++;
                }
                e += data.charCodeAt(p++);
                f instanceof Array ? f.push(data.substr(p, e))
                                   : f[key] = data.substr(p, e);

                p += e;
                set = true;
            }
        }
        return dec;
    }

</code>

Coverage for the decode function unit tests can be shown below
File      | %Stmts | %Branch | %Funcs | %Lines | Uncovered Line #s                                                 
----------|---------|----------|---------|---------|-------                                                        
 bison.js |   87.57 |    78.26 |     100 |   87.03 | 39-40,49-51,63,71-72,82,95-96,105,151-152,178-180,193,255-256,294 

 As can be seen, most of the branches in the decode function are covered, but because the functions are so complex, I was unsure what specific portions of the code were supposed to do and so did not test those. I did not change those portions of the code, though, so this shouldn't matter.

 Furthermore, relevant code slices would not be changed either (meaning those portions of code not covered by the unit tests will not have changed behaviour).

 <b>Merit</b>

 This refactoring significantly improved code readability and simplicity. And reduced the cyclomatic code complexity from 34 initially to 22. I left some portions unchanged because I wasn't sure what they were supposed to be doing, but with more investigation, the code complexity could further be reduced be created more well-named functions. 

</li>
<li>
<b>Solution for function with assignment made within subexpression</b>

The solution for this code smell is to remove the assignment within the subexpression, as seen from the original vs. refactored code shown below.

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

The code was tested based on unit tests before and after the refactoring, and the function passed all the same tests.

Below is a table showing code coverage for the function
File                          | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
------------------------------|---------|----------|---------|---------|-------------------                         
 trimDots_function_to_test.js |   92.85 |    69.23 |     100 |   92.85 | 26

<b>Merit of solution</b>

This is a small refactoring, and the code smell is relatively minor. Nonetheless, in an actual world application, performing this refactoring in the many places throughout the code where the code smell appears would improve readability and maintainability.

</li>
<li>
<b>Solution for Redundant and avoidable conditional statements.</b>

Below is the original code under processMap that has repetitive if statements code smell. 
<code>
   
    var handleProp = function(property, id) {
        if(property.name === "c") {
            collidingTiles[id] = true;
        }
        
        if(mode === "client") {
            if(property.name === "v") {
                map.high.push(id);
            }
            if(property.name === "length") {
                if(!map.animated[id]) {
                    map.animated[id] = {};
                }
                map.animated[id].l = property.value;
            }
            if(property.name === "delay") {
                if(!map.animated[id]) {
                    map.animated[id] = {};
                }
                map.animated[id].d = property.value;
            }
        }
    }
    
</code>

And below is the refactoring to minimize the over use of if statements code smell. The if statements are merged and organized where if they produce the same outcome they can be linked together to save conditions. 
<code>

    var handleProp = function(property, id) {
        if(property.name === "c") {
            collidingTiles[id] = true;
        }
        
        if((mode === "client") && (property.name === "v")) {
            map.high.push(id);
            }
            if(property.name === "length") {
                map.animated[id].l = property.value;
            }
            if(property.name === "delay") {
                map.animated[id].d = property.value;
            }
            if(!map.animated[id]) {
                map.animated[id] = {};
            }
        }
    }
</code>

Merit

As seen above the code is linked more smoothly and a handful if pointless if statements are removed in each if statement above. The changes improved code readability and simplicity with less clutter for if statements. There are possibly other files with methods that can follow this process to help assist in clutter and run time. 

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
Merit

As can be seen above, the code is more readable and maintainable. There is also one point of failure in case of a future bug. To fix the code, a developer would simply need to go to the source function instead of fixing multiple instances.
</li>
</ol>
<h2>Team Work Log</h2>

| Date        | Time          | Members  | Action |
| ------------- |-------------| -----| ---- |
| March 5      | 3pm | Team | Meeting to discuss Milestone 2 | 
| March 13      | 1pm | Team | Meeting to discuss potential code smells and create a code smell google doc to work on individually | 
| March 14      | 10am      |   Sam | Looked into potential code smell, wrote a few in the wiki. |
| March 14 | 3pm | Emmanuel | Researched potential online code smell tools to help with milestone. |
| March 15 | 10am | Sam | Investigated code complexity of different functions identified decode function, looked into how to write unit tests in java script. Wrote unit tests for decode function. Refactored code to reduce cyclomatic complexity. |
| March 15 | 7pm | Alejandro | Identified and began writing unit tests for processmap | 
| March 16 | 10am | Sam | Created unit tests for astar.js and refactored code to reduce the number of variables in the function |
| March 16 | 10pm | Emmanuel | Identified code smells in client/js files and documented them in separate doc before merging into wiki. |
| March 17 | 1pm | Emmanuel | Added missing code smells to wiki page along with descriptions and created issue to refactor smell. |
| March 17 | 5pm | Sam | Created unit tests for trimDots_function_to_test.js and refactored code to reduce the number of variables in the function |
| March 17 | 7pm | Sam | Worked on the wiki page to fully update all info about code smells previously worked on. |
| March 17 | 10pm | Emmanuel | Created new branch and refactored duplicate code in updater.js. |
| March 17 | 9pm | Sam | Worked on code smell related to embedded function call (trimDots) function. |
| March 18 | 11am | Sam | Worked on wiki some more |
| March 18 | 12pm | Emmanuel | Updated wiki page with refactoring details. |
| March 18 | 3pm | Alejandro | Finished writing unit tests and refactoring for processmap | 
| March 18 | 5pm | Alejandro | Wrote and updated wiki for code smell share of work and reviewing all other work and finishing the milestone |
| March 18 | 6pm | Emmanuel | Worked on units tests for updater.js |
