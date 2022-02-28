## Program Overview

In my program, I plan on taking an INPUT from the USER. The program will be a number guessing game in which the user has to guess the number that the program has randomly generated. The user will have ten tries to guess a number between 1-100. The program will also provide hints, such as alerting the user if the number was too or too low by comparing the user's input to the correct value. If the user correctly guesses the number, there will be a displayed message of "Congratulations, you guessed the number!" If the user exceeds the 10 tries, then there will be a message displayed, "Game over."

### Inputs
The user will provide inputs in the form of numbers from 1-100. It is essential that the user provides these numbers, since the game is dependent on the user's participation. 

### Lists
There will be lists exhibited inside of the code, since the numbers given by the user input will be stored inside a list. numbers = [] The list of guesses will be displayed by the program in order to make the program more user friendly. This lets the user know how many guesses they have left as well as what values they previously tried.

### Procedure
Procedure for the program will be limited by the inputs the user gives, as well as an flexible 10 chances for the user to estimate the correct value. There will be functions which compare whether that limit has been exceeder or if the user was able to succeed within the constraints. 

### Sequencing
Sequencing will be shown in the 'for' loops that will be inside the functions. Having 'if' and 'else' statements in proper ordering to determine things, such as making the correct comparison whether the user's guess is the correct value or if they need to continue the game. 

### Selection
Selection will be shown in the 'if ' and 'else' statements, in order to display the list of guesses, if the player has won or lost, or if their guess was too high or too low. 

### Iteration
Iteration will be shown by going through each element of the list to display it using the 'for i in range'. These values are the previous guesses by the user. 



Written Responses
The plans for the written responses are encapsulated by the Initial create task project overview, and explaining how the program implements into the project's games page, the procedures the user input goes through to return the output, and explains how the numbers they give play a role in the output.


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
In the first call, the functions are calling for the outputs from function() and displaying it on the screen with alert. This is testing to see whether the user has exceeded their allowed number of tries and it is providing a button to reset the game. 

In the second call, the function is getting the output from the function() to say that the function has stopped running. This call exists in order to provide the user with the opportunity to restart their paly of the game with another opportunity. 

Conditions tested by the first and second calls are whether the player has exceeded their ten tries limit, if they have won, and if they want to continue. 

The result of the first call is that the screen will tell the user that the game is over. The result of the second call is that the program will give the user the option to play another round and it will reset the game. 