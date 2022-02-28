Overall Purpose: The purpose is too provide a fun game that makes you think. It requires some parts of luck but you need to know where to place the numbers.

Functionality: The functionality demonstrated was the implementation of the strike ball game using user input. I showed the game working with the ball and strikes shown with a description of both of them.

Input/Output: The input of the program was the 3 digit numbers that I entered and the output is the strikes and balls shown. The output is the result with the similarity between the randomly generated number and the guessed number.

First Program Code Segment:
   1st digit: (0-9)
            </td>
            <td>
                <input class="text" type="text" name="d1" size="7">
            </td>
        </tr>
        <tr>
            <td>
                2nd digit:(0-9)
            </td>
            <td>
                <input class="text" type="text" name="d2" size="7">
            </td>
        </tr>
        <tr>
            <td>
                3rd digit:  (0-9)
            </td>
            <td>
                <input class="text" type="text" name="d3" size="7">
            </td>

Second Program Code Segment:
 function calculator() {
            var ns = 0; // # strike
            var nb = 0; // # ball
            if (digit1 == document.input.d1.value) { //if #1 is correct increase strike
                ns++;
            } else if (digit2 == document.input.d1.value || digit3 == document.input.d1.value) { //if #1 is correct but out of place increase ball
                nb++;
            } else { // if not do nothing
            }
            if (digit2 == document.input.d2.value) { //if #2 is correct increase strike
                ns++;
            } else if (digit1 == document.input.d2.value || digit3 == document.input.d2.value) { //if #2 is correct but out of place increase ball
                nb++;
            } else {  //if not do nothing
            }
            if (digit3 == document.input.d3.value) {  //if #3 is correct but out of place increase ball
                ns++;
            } else if (digit1 == document.input.d3.value || digit2 == document.input.d3.value) { //if #3 is correct but out of place increase ball
                nb++;
            } else { //if not do nothing
            }
            document.input.ns.value = ns; //input # of strikes to global variable
            document.input.nb.value = nb; //input # of balls to global variable
            return (ns);
        }

Name of List Used:
document.input.d1.value, document.input.d2.value, document.input.d3.value

Describe the data in list:
The data represents the inputted digits that are user input.

Explaining Selected List and Complexity:
The selected list manages complexity because makes sure to keep all the inputted values in one location. This list stores the values that run the rest of the function so they are key to the program. Just using the strike and ball game requires the list to store the numbers that are inputted and then converting them to the strike or balls. These digits in the list are kept and converted into the strikes and balls which updates it.

First Code Program Procedure:
 function calculator() {
            var ns = 0; // # strike
            var nb = 0; // # ball
            if (digit1 == document.input.d1.value) { //if #1 is correct increase strike
                ns++;
            } else if (digit2 == document.input.d1.value || digit3 == document.input.d1.value) { //if #1 is correct but out of place increase ball
                nb++;
            } else { // if not do nothing
            }
            if (digit2 == document.input.d2.value) { //if #2 is correct increase strike
                ns++;
            } else if (digit1 == document.input.d2.value || digit3 == document.input.d2.value) { //if #2 is correct but out of place increase ball
                nb++;
            } else {  //if not do nothing
            }
            if (digit3 == document.input.d3.value) {  //if #3 is correct but out of place increase ball
                ns++;
            } else if (digit1 == document.input.d3.value || digit2 == document.input.d3.value) { //if #3 is correct but out of place increase ball
                nb++;
            } else { //if not do nothing
            }
            document.input.ns.value = ns; //input # of strikes to global variable
            document.input.nb.value = nb; //input # of balls to global variable
            return (ns);
        }

Second Code Program Procedure:
 function result(action) {
            Act = (action == 0) ? 0 : Act;
            switch (Act) {
                case 0: // initilization
                    initialization();
                    Iteration = 0;
                    document.input.d1.select();
                    document.input.bn.value = "Start";
                    Act = 1;
                    break;
                case 1: // check the digit values from 0-9 and then run through rest of the code
                    if (document.input.d1.value >= 10) {
                        document.input.d1.value = "Invalid Input";
                        document.input.d1.select();
                        Act = 1;
                    } else if (document.input.d2.value >= 10) {
                        document.input.d2.value = "Invalid Input";
                        document.input.d2.select();
                        Act = 1;
                    } else if (document.input.d3.value >= 10) {
                        document.input.d3.value = "Invalid Input";
                        document.input.d3.select();
                        Act = 1;
                    } else {
                        document.input.bn.focus();
                        Act = 2;
                    }
                default: // calculate the result
                    if (calculator() >= 3) {
                        document.input.bn.focus();
                        document.input.bn.value = "You win! (" + Iteration + ") Play Again?";
                        Act = 0;
                    } else {
                        Iteration++;
                        document.input.d1.select();
                        document.input.bn.value = "Guess (" + Iteration + ")";
                        Act = 1;
                    }
                    break;
            }
            return (false);

General Identified Procedure:
In general the procedures calculate the balls and strikes from the inputted number and initializes the function. The calculator calculates the inputted number while the action function starts the action and then checks the digits to make sure they are in range. They are both important to the function as they check and calculate the digits to run them through the program. These are the main functions of my baseball game.

Detailed Identified Procure:
The procedure is from the function calculator and this is the key part of my code This is the procedure that identifies the numbers that are user inputted and compares them to the randomly generated number at the beginning. It identifies each digit individually and places it as a ball, strike, or neither.

First Call:
 default: // calculate the result
                    if (calculator() >= 3) {
                        document.input.bn.focus();
                        document.input.bn.value = "You win! (" + Iteration + ") Play Again?";
                        Act = 0;
                    } else {
                        Iteration++;
                        document.input.d1.select();
                        document.input.bn.value = "Guess (" + Iteration + ")";
                        Act = 1;
                    }
Second Call:
<input type= "button" style="background-color: lightpink" class="text" type="submit" name="bn" value="Start" onClick="result(2)">

Condition tested by 1st call:
The condition tested is the calculator and it shows whether the number is correct or if the player has to keep guessing the number.

Condition tested by 2nd call:
The condition tested by the result function is the button and it makes sure that once the digits are tested that they can be used to guess the number that is randomly generated.

Result of 1st Call:
Correct or Guess Again

Result of 2nd Call
Invalid Input or Guess (edited) 