# Tic Tac Toe Create Task

### Purpose of our Project: The purpose of our Create Task is to simulate a modified version of the Tic-Tac-Toe game.

## Description of Project: 
#### 

#### We plan to make it as easy as possible to contact us.

| Row Description | CB Requirements | How our program meets this requirement |
| --------------- | --------------- | -------------------------------------- |
| Row 1 - Program Purpose and Function | Input, Output, Program Functionality | **Input:** Our program will take multiple inputs from the user. The first input will be the user's name, which the program will use to greet the user. The next input will be the difficulty level of the game either easy, medium, or hard. The last input will be to ask the user which character they would like to play as in the game either "X", "O", or a triangular character in harder levels. **Output:** Our game will have various outputs. The first output is the character that will oppose the player (either "X" or "O"). This output will be displayed on the player's screen's gameboard. Another output will be if the player has won the game or not, and an alert if the column, row number is entered incorrectly. **Program Functionality:** The program will display a gameboard with both rows and columns. The user will be prompted to enter which character they would like to play as, the difficulty level they want to play at, and to enter their name. The game will display a gameboard and allow the user to place their piece by typing it in the format of "column,row". The program will place its piece accordingly and will keep the score of the game. |
| Row 2 - Data Abstraction | Program Code Segment, Lists, List Being Used | One code segment that we will write is for the grid for the gameboard. We will reference this board when writing our program. The grid will allow the player to put their piece wherever they want on the board. The list will be used in a function where the program will be able to place its piece relative to where the player kept theirs. Another list we will use is for the questions we will ask the user to receive user input at the start of the game. |
| Row 3 - Managing Complexity | Show list being used to manage complexity, How would the program be written without this list | The list makes the computer's turn easier, as it shows the computer where they need to put their piece (relative to the player's move). Our list can also be used to keep track of scores and moves efficiently. |
| Row 4 - Procedural Abstraction | procedure, parameter, the functionality of procedure, where the procedure is being called, how does the procedure impact the program |
|Row 5 - Purpose| Describe purpose, functionality of program in the video, and input/outputs of program in the video| The purpose of our project is to be a traditional and staple game in all of our lives, but with new additions. We wanted it to be a fun leisure activity for family and friends.|

|Collection Type|Show two program code segments with 1: how data has been stored in a collection type, and 2: shows that the data in the same list being used is part of fulfilling program purpose| We're going to be using databases when saving the scores of the rounds of tic-tac-toe. Right now, we estimate that we can use iteration to continue the games after each one is over until a round is over, as well as possible dictionaries if we use an API. |

|List being used|Identify name of the variable, and describe what the data contained in the list is representing in the program | We plan to use lists in our program when visualizing the board. We can probably convert a tuple into a list of lists and iterate through using a for loop. Later, we can modify this to make it more aesthetically pleasing.|

|Student-developed algorithm/procedure|Should have one parameter that affects procedural functionality, one code segment where student-developed procedure is called| We plan to have this done when we're done coding!|

|Procedure| We will use this and procedural abstraction throughout when calling functions. A prominent example of this would be the print function.|
|Parameter|Some parameters that might be used throughout might simply be the X and O's since those, most popularly, will show up on the board. We might have a function in Python like _def ttc(X, O)_|
|Algorithm|As I said before, we will use iteration when doing rounds and also when placing symbols on the board itself. We will use booleans as well, which will take both sequencing and selection into account.|
|Argument(s)|We will probably use arguments when calling our functions. An example might look like this: _ttc(X,O)_  |
