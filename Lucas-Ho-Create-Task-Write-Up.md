## 3a
* The purpose of my create task is to make a guessing game that users can interact with. It uses functions, lists, sequencing, and a lot of other things to help make the game work. 
* The first part is the one where you search for a shirt and it gives the list of data about the shirt. Here, I have a stored list of data and there is a function that gets the output based on the input. For the second part, you click buttons and answer questions truthfully about the shirt.
* The outputs are all based on the input. When you type in a shirt, it will go through the function and give you the output, which is the data of the shirt you imputed. For the buttons, the outputs happen because of the button you clicked. If you click yes, you will get to the next question.

## 3b
![iamge](https://github.com/NinjaBreadLord/super-duper-bassoons/blob/main/static/assets/lucasp/Screenshot%202022-02-27%20100200.png)
![iamge](https://github.com/NinjaBreadLord/super-duper-bassoons/blob/main/static/assets/lucasp/create%20task%20list%20used.png)

* The name of the list is tableshirts. The id is tableshirts. 
* The data in the list shows the information about each shirt. You can use the information to play the game.
* This list manages complexity because it makes the actual script writing for the function easier. Instead of having to write out each word about the shirt for the function and then make a table and display only one, you assign an id to each row so it can be easier in the function. Without the list, the code wouldn't be possible because then I wouldn't only have one row showing when you searched one shirt. You just put an id and getElementById to get that row.

## 3c
![iamge](https://github.com/NinjaBreadLord/super-duper-bassoons/blob/main/static/assets/lucasp/create%20task%20list%20used.png)
![image](https://github.com/NinjaBreadLord/super-duper-bassoons/blob/main/static/assets/lucasp/Procedure%20Called.png)

* The procedure is for a search bar. Based on the shirt you type in, a certain row of data appears. If you search for a shirt, it finds the data and displays it. Because it is able to display data about the shirts, it allows users to then play the game by clicking yes or not buttons.
* The procedure's name is called "input" and what it does is it hides and unhides certain table rows that contain the data from the list. It hides and unhides certain rows based on which shirt the user searches. If you searched for Nike shirt, it would unhide the data for the Nike shirt but keep all the other data hidden. I assigned ids for each row of data so when you search up a shirt, it will unhide it. Also, in the buttons, I have functions for each button, and if you click that button, it has a certain output. 

## 3d
* The first call is for the search bar. What it does is it calls the id for terms, which is the id of the search bar. It uses the search bar for the function to work.
* The second call is for the buttons. There are multiple functions, but there are ids for each button, so it calls each button for each function so there can be a procedure for each button so it is actually clickable and has results.
* The condition for the first call is if the user typed in a certain shirt, it will display the data for that shirt. For the function to work, the words searched by the user have to match one of the listed shirts. 
* The condition for the second call is that if that button is clicked, then it goes through the function and executes the function. If the button is clicked, then the function will work.
* The result for the first call is for the data of the searched shirt to appear. Once the function has been done, and all the conditions are met for the call, then the function goes through the procedure and makes certain rows appear. 
* The result for the second call is for new questions and buttons to appear. If a user clicks the yes button, it will take them to the next question until the game guesses the shirt. 

## Video
https://youtu.be/nxupFfBYfZ0