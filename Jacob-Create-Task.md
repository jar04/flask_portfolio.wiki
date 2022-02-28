## Program Overview

In my program, I plan on taking an  INPUT from the USER. It will ask for 5 numbers, and then once the numbers are given, we will display (MIN) (MAX) (AVG). The numbers will be put into a list, and once the user selects a button, the procedure will be called and run through the numbers. Then it will display the function result, minimum will display lowest to highest, maximum will display highest to lowest, and average will average the numbers in the list.

### Inputs
Inputs will be given as prompts for numbers by the users. Should a number not be given, a proper response will be displayed. int(input("Numbers...etc"))

### Lists
Lists will be exhibited inside of our code, as the numbers given by the user input will be stored inside a list. numbers = []

### Procedure
Procedure for us will be limited by the inputs the user gives, as well as a 5 number limit, and it will be named 'numinput()' which will be called on later. if number > 100 or number < 0

### Sequencing
Sequencing will be shown in the 'for' loops that will be inside our functions, having 'if' and 'else' statements in proper ordering to determine things like the highest number in a list, the lowest number, and when to add to i to go through the list.

### Selection
Selection will be shown in our 'if ' and 'else' statements, to select if a certain variable will be chosen to go in the front of a list (min/max).

### Iteration
Iteration will be shown by going through each element inside of our lists using the 'for i in range'

### Inputs
Inputs from our users will be run through our procedure, which's output will be called to finally print it to the user. This output will be determined by the user input, and will vary depending on what numbers are put in. This will be put into our games page as a PBL project.



Written Responses
Our plans for the written responses are encapsulated by our Initial create task project overview, and explaining how the program implements into our project's games page, the procedures the user input goes through to return the output, and explains how the numbers they give play a role in the output.


### 3a
The overall purpose of the program is that the user is supposed to guess what number that the program has "selected". The program has to randomly generate and select a number from 1-100 and the user has to correctly guess that number within 10 tries. It meets all CB requirements. The overall purpose of the program is that the user is supposed to guess what number that the program has "selected". The program has to randomly generate and select a number from 1-100 and the user has to correctly guess that number within 10 tries. It meets all CB requirements. The overall purpose of the program is that the user is supposed to guess what number that the program has "selected". The program has to randomly generate and select a number from 1-100 and the user has to correctly guess that number within 10 tries. It meets all CB requirements. 

### 3b
`const guesses = document.querySelector('.guesses');`
`const guessField = document.querySelector('.guessField');`
`guesses.textContent += userGuess + ' ';`

` if (userGuess === randomNumber) {
                lastResult.textContent = 'Congratulations! You got it right!';
                lowOrHi.textContent = '';
                setGameOver();`

The data in the list represents the guesses which the user made. The list is necessary in displaying the guesses that the user made.

### 3c
`if (userGuess === randomNumber) {
                lastResult.textContent = 'Congratulations! You got it right!';
                lowOrHi.textContent = '';
                setGameOver();
            } else if (guessCount === 10) {
                lastResult.textContent = 'GAME OVER';
                lowOrHi.textContent = '';
                setGameOver();
            } else {
                lastResult.textContent = 'Wrong!';
                if(userGuess < randomNumber) {
                    lowOrHi.textContent = 'Too low!' ;
                } else if(userGuess > randomNumber) {
                    lowOrHi.textContent = 'Too high!';`
It is called after the user provides an input.  The program goes through selection and iteration in order to determine whether the user was able to correctly guess the value. In order to replicate the procedure, these are the necessary steps: the guess must be stored in the memory, the previous guesses must be stored in the list, and there must be logic for each guess. First, the program randomly generates a value and the user must try and input the correct value. That requires the developer to request input and then define a variable to store that information. Next, through iteration and sequencing, the program compares the input to the randomly generated value which it "thought of". If it's incorrect, it will state too high or too low to give the user a chance. However, if the user exceeds their ten chances, the program will state game over. 

### 3d

`function setGameOver() {
            guessField.disabled = true;
            guessSubmit.disabled = true;
            resetButton = document.createElement('button');
            resetButton.textContent = 'Start new game';
            document.body.appendChild(resetButton);
            resetButton.addEventListener('click', resetGame);
        }
`
  `      function resetGame() {
            guessCount = 1;
            const resetParas = document.querySelectorAll('.resultParas p');
            for (const resetPara of resetParas) {
                resetPara.textContent = '';
            }`
The overall purpose of the program is that the user is supposed to guess what number that the program has "selected". The program has to randomly generate and select a number from 1-100 and the user has to correctly guess that number within 10 tries. It meets all CB requirements. The overall purpose of the program is that the user is supposed to guess what number that the program has "selected". The program has to randomly generate and select a number from 1-100 and the user has to correctly guess that number within 10 tries. It meets all CB requirements. The overall purpose of the program is that the user is supposed to guess what number that the program has "selected". The program has to randomly generate and select a number from 1-100 and the user has to correctly guess that number within 10 tries. It meets all CB requirements. It is called after the user provides an input.  The program goes through selection and iteration in order to determine whether the user was able to correctly guess the value. In order to replicate the procedure, these are the necessary steps: the guess must be stored in the memory, the previous guesses must be stored in the list, and there must be logic for each guess. First, the program randomly generates a value and the user must try and input the correct value. That requires the developer to request input and then define a variable to store that information. Next, through iteration and sequencing, the program compares the input to the randomly generated value which it "thought of". If it's incorrect, it will state too high or too low to give the user a chance. However, if the user exceeds their ten chances, the program will state game over. 
