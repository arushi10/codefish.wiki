[Link to Video](https://drive.google.com/file/d/1HyN55DX2iZLsKuHZHSjRwV4LmbwRt5cQ/view)

[Alternate Video](https://drive.google.com/file/d/10Xnm2--FqZh7b7img4-m4hlo4A1ynbVh/view)

3. a)i. The purpose of the program is to provide students with a quiz as a study tool to asses their knowledge of AP Computer Science Principles.
3. a)ii. The video demonstrates the user taking the quiz. To input their answer to the question, the user must select either the true or the false button. The program provides them with their score.
3. a) iii. The input is the button that the user clicks. The output is the score.

3. b) i. 
var questionArray = ["Question 1", "Question 2", "Question 3", "Question 4", "Question 5"]

3. b) ii. 
document.getElementById("question1").innerHTML = questionArray[0];
document.getElementById("question2").innerHTML = questionArray[1];
document.getElementById("question3").innerHTML = questionArray[2];
document.getElementById("question4").innerHTML = questionArray[3];
document.getElementById("question5").innerHTML = questionArray[4];

3. b) iii. The list is called questionArray

3. b) iv. The list contains the question bank

3. b) v. The list allows the questions to be randomized.

3. c) i.
function truee(){
   score = score + 1;
   window.alert(score);
}
function falsee(){
   score = 0;
   window.alert(score);
}

3. c) ii. 
<button type="submit" id="truee" onclick="truee()">True</button>
<button type="submit" id="falsee" onclick="falsee()">False</button>

3. c) iii. The procedure adds a point to the score variable if the answer is correct, and displays the score as an alert.

3. c) iv. The event listener for the algorithm is the submit button. Once the button is clicked, the function either adds 1 to the score variable or keeps the value assigned to the score variable the same (depends on the button clicked)

3. d) i. The call varies based on the button clicked.

3. d) ii.  Each call tests whether the score variable displays the correct value.

3. d) iii. The result of the call is the score variable.

Original Plan:
Computer Science Quiz

Program Purpose: Create a multiple-choice quiz to test a student's computer science knowledge.

Input: Checkboxes (only one checkbox can be checked per question). Submit button at the end of the quiz.

Output: Display the text "correct" or "incorrect" based on which checkbox the user selected. Create a variable called "score" that temporarily stores the student's total score for that round.

Lists: Stores different questions and answers when querying from database. The rows in the database will be represented as lists in the program.

Procedure: Randomize the question order. Return "correct" or "incorrect" based on checkbox selected.

Parameters: The checkboxes that the user selected.

Sequencing: The steps of the algorithm are retrieve and display questions from database in a randomized order, user input (checkbox), procedure that gets answers from database, and return quiz score.

Selection: Return different outputs based on the checkboxes checked.

Iteration: Regenerate the test, so people can take it again.

Database: Store questions and answers as tables. The primary key is question number and answer number. Create a test table that generates a quiz, but does not randomize.

Current Project:
User input is selecting a checkbox. The program allows the users to see if they answered the questions correctly or incorrectly. We chose not to use databases but are still using data collection.
