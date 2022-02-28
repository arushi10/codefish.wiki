
Create Task One-Minute Video Link: https://youtu.be/GS8T8rPw3Jo

## 3A:
Purpose: We wanted to make a tic-tac-toe game that is modified to hopefully entertain users with advancement from the traditional game.

Functionality: We stuck to a lot of the traditional aspects. We have two players (x and o) with two levels of difficulty (easy and hard). Scores are recorded and updated as the games continue, and best out of three wins. 

Inputs/Outputs: We have users able to put in their names, click on grids to play the game, and we allow them to choose their level of difficulty.

## 3B:
Two program code segments:

![3Bp1](https://github.com/arushi10/codefish/blob/e7d48d8cdb5de8ded15cdb0ce52739b7cc99d048/static/assets/saumya_images/3B(1).JPG)
![3Bp2](https://github.com/arushi10/codefish/blob/e7d48d8cdb5de8ded15cdb0ce52739b7cc99d048/static/assets/saumya_images/3B(2).JPG)

This winCombos list shows how data has been stored in a list because winCombos represents all the possible combinations to win.
This fulfills the program’s purpose because it basically identifies the indexes of winCombos and the indexes the pattern that won in the gameWon function and compares them. Then it says, if player 1 wins, then it should highlight it in blue versus if the computer wins, which should highlight it in orange.

The name of the variable representing the list being used in this response is winCombos, and the data in this list which is represented in the program is the total winning combinations.

## 3B Continued:
Program code segment that shows a list being used to manage complexity: winCombos 
![3Bp3](https://github.com/arushi10/codefish/blob/e7d48d8cdb5de8ded15cdb0ce52739b7cc99d048/static/assets/saumya_images/3B(3).JPG)

WinCombos manages complexity because without it, we would not be able to comparatively assess whether a tie or x or o has won. We originally label the individual boxes in the table with a number so that we can put which numbers in a row would constitute as a win. Thus, without this array of arrays, we wouldn’t have the sufficient data to evaluate the results of our game, resulting in an astray arrangement of x’s and o’s.


## 3C:

![3Cp1](https://github.com/arushi10/codefish/blob/e7d48d8cdb5de8ded15cdb0ce52739b7cc99d048/static/assets/saumya_images/3C(1).JPG)

First, we define the gameOver (gameWon) function. We first go through every index of the winning combination for this specific game, and based on the player that wins, set the combination background color equal to either blue or orange.

We then call this function later on in the turn function, to let us know that if someone wins, we should end the game. 

## 3C Continued: 

![3Cp2](https://github.com/arushi10/codefish/blob/e7d48d8cdb5de8ded15cdb0ce52739b7cc99d048/static/assets/saumya_images/3C(2).JPG)

In this function, we define checking a tie for the game. We have selection when we check if there are any empty squares left. We have iteration with a for loop to go through every square and make it purple and disable the user from clicking anymore. We have sequencing throughout since the if statement leads to the for loop which leads to purple/end of EventListener.

## 3D:

![3Dp1](https://github.com/arushi10/codefish/blob/e7d48d8cdb5de8ded15cdb0ce52739b7cc99d048/static/assets/saumya_images/3D(1).JPG)
![3Dp2](https://github.com/arushi10/codefish/blob/e7d48d8cdb5de8ded15cdb0ce52739b7cc99d048/static/assets/saumya_images/3D(2).JPG)


___________________________________________________________________________________________________________________________________

![3Cp3](https://github.com/arushi10/codefish/blob/e7d48d8cdb5de8ded15cdb0ce52739b7cc99d048/static/assets/saumya_images/3D(3).JPG)


In the first code segment, the entries for each player are compared with the win combos to see if there is a match.

In the second, we’re checking for each index that has been played by each player compared with the win combos, and we stop the game.


This results in the end of the game. As is visible, we get the indexes with the win combinations (ex: index 0, with index 0, 1, 2). Based on every element in the win (ex: 0,1,2) we’re checking the plays or places that have been played on the board and checking if the index of the element is more than -1. This is just letting us know if the player played in EVERY SPOT that counts for a win, and loops through each of the combinations. So, as an example, has 0,1,2 been played? 3,4,5? Etc. Then, we identify the index and the player that won based on the gameWon function and we thus end the game and return it.


This function results in checking the indexes of the winCombos list/array and compares it to the indexes that the user has inputted for their character. If the indexes match, and a character has won, the program uses a ternary operator to display a blue grid/message if the user has won and an orange grid/message if the computer has won.





