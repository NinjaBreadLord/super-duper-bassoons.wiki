Create task code: https://drive.google.com/drive/folders/1Mpjk_EpAOS2Og1_rsMBU7swsvfdikm18?usp=sharing

Create task video:
https://streamable.com/ofoubw
### Performance Task Idea: Memory Game
* My performance task centers around a memory game for our website.
* The page will be in the form of a pop-up that activates when a user first visits either one of the store pages.
    - It will ask the user if they are interested in possibly earning a 25% discount on their first order.
    - In order for the user to win this discount, they must complete the game, following the instructions.

***
### How it works
* A user will interact with cards that are laid out on the screen.
* They will have only one chance to look at a card.
* They will then have a chance to click another card to see if the two cards match.

![](https://github.com/NinjaBreadLord/super-duper-bassoons/blob/eae82b2c56a8afc362814301fecb3a2c71e3f3e8/static/assets/Jun/ex.png?raw=true)

This picture can be used as reference; the black cards are ones that have yet to be unturned, while the white card shown has been turned around. -> In this situation, the user would have 1 try to match this white card to another white card from the unturned pool of cards.

* The user will then proceed to click a different card, hoping it to be a match
    - If it is a match, then both cards will be flipped up, eliminating them from the possible matches.

![](https://github.com/NinjaBreadLord/super-duper-bassoons/blob/eae82b2c56a8afc362814301fecb3a2c71e3f3e8/static/assets/Jun/ex2.png?raw=true)

The screen would look something like this if that were to happen.

* However, if the card is not a match, then they will both be turned upside down, and cannot be turned back up. The game is still able to function because the user is now aware of the locations of two possible matches.

![](https://github.com/NinjaBreadLord/super-duper-bassoons/blob/eae82b2c56a8afc362814301fecb3a2c71e3f3e8/static/assets/Jun/ex3.png?raw=true)

This is what the front-end would look like if the user chose a card that was not a match. Red and white are both flipped cards, but are not the same, so they will be turned back down in a second to look like this:
![](https://github.com/NinjaBreadLord/super-duper-bassoons/blob/eae82b2c56a8afc362814301fecb3a2c71e3f3e8/static/assets/Jun/ex4.png?raw=true)

The two cards would be flipped back over, and the user would have to try a different variation to get a match, without being able to turn over the cards that they have already chosen.

* This will be unique to our website because the red, white, and black boxes shown to model as an example will be replaced with pictures of tea and tee. This will help the user learn more about the tea and tee we have available while also having an opportunity to receive a discount.


# Requirements
| Requirements| How I plan on meeting them |
| ------------- | ------------- |
| Use of List/Collection Types  | Using the database to access images in a random order |
| Input  | User input is done through the cards  |
| Procedure | Functions that take the input and produce an output as a result |
| Algorithm | Iteration of image display, sequencing of image backs, and Javascript functions to flip images and match them |
| Calls to procedure | Card calls to procedure based on input |
| Instruction for output | Instructions on screen |
| Comments and Acknowledgements | Present throughout the code |

---
[Final code*](https://github.com/NinjaBreadLord/super-duper-bassoons/commit/994fc5870d4667ac66be7398405d24dda9148cea)

---
# Written Responses
3a.
i. The overall purpose of my program is to encourage users to explore our website more. It also gives a way for users to receive a discount while also learning about the various types of tea that we have available in our tea shop.

ii. In the video, the functionality of the program is shown through the flipping of two cards and the corresponding algorithm that determines whether the two cards were a match or not. Since they were not matches, there was an alert that popped up that stated that they were not matching. Once the page was refreshed and a match was made, an alert popped up that stated that a match was made and that the user is to receive a 5% discount.

iii. The input in the video is the user clicking on a card. They will click on two different ones in order to hopefully make a match. The output of this is an alert either stating that they received a discount and/or that they got a match, or that they didn't get a match but can try again. The input, or the cards selected, makes the output vary in tandem.

3b. 
i. ```const backs = [
            '/static/TeaPictures/cloudandmist.jpg',
            '/static/TeaPictures/green_tea.png',
            '/static/TeaPictures/cloudandmist.jpg',
            '/static/TeaPictures/xingongyi.jpg',
            '/static/TeaPictures/formosared20.jpg',
            '/static/TeaPictures/formosared20.jpg',
            '/static/TeaPictures/xingongyi.jpg',
            '/static/TeaPictures/nativecultivarreserve.jpg',
            '/static/TeaPictures/green_tea.png',
            '/static/TeaPictures/nativecultivarreserve.jpg'
        ];```
ii. ```picId = 'card_id' + i; //cycle through array for card ids
        imgSrc = "<img src='" + backs[i] + "' />"; //cycle through array for image sources
        document.getElementById(picId).innerHTML = imgSrc;```
iii. The name of the image list is 'backs' as in the backs of the card.
iv. The data contained in my list represents the various types of tea images that can be exposed as a result of flipping over a card.
v. Without my list, my program code would have to cycle through and repeat the steps of giving the picture an id, identifying the image source, and displaying said image 10 times, which would make my code extremely inefficient and clunky.

3c.
i. 
```function loadpics(picsNum) {
        newDiv = document.createElement("div"); //create div
        document.getElementById("main").appendChild(newDiv); //assign div to id
        let i=0;
        let k=-1; //indexing at -1 allows for variable storage in flip function
        while(i<picsNum){
            newBtn = document.createElement("button");
            newBtn.id = 'card_id' + i;
            let j=i;
            let m=k;
            newBtn.innerHTML = "<img src='https://opengameart.org/sites/default/files/card%20back%20black.png' />";
            newBtn.onclick = function () { flip(j, m);}
            newDiv.appendChild(newBtn); //append cards to created div
            i++;
            k++;
        }
    }
```
ii. ```<body onload="loadpics(10)">```
iii. The identified procedure displays 10 different pictures of cards. This contributes to the overall functionality of the program because the images are the same, meaning that the user has no way of knowing what is on the backside of each image.
iv. The function has a parameter, picsNum. It begins by creating a new div that is appended with the id "main." This allows the div to be able to be used a parent node. There are two variables, i and k, which are indexed at 0 and -1 respectively. The variable i is being used to store the image value, while the variable k is being used for a match function that is called in the flip function. There is a while loop for picsNum which allows for 10 different pictures to be displayed. The pictures are under a button tag. When the button is clicked, it will call a flip function that reveals a tea image depending on the button clicked. The variable j is then equated to i and the variable m is equated to k and these are the parameters of the flip function that is being called. The procedure ends with i and k being incremented every time in order for them to be used.

3d. 
i. ```<body onload="loadpics(10)">```
This is the first call to the procedure. This call activates the entire procedure itself but mostly serves to be used as a way of loading 10 different images of the card code.
```<div id="main"></div>```
This is the second call to the procedure. The call is referencing the div that has been created. The buttons, or images, that have been appended to the div will then be able to be displayed due to this call.
ii. In the first call, the condition that is being tested is if the webpage has been loaded. In the second call, what is tested is if the buttons have been appended to the div.
iii. The result of the first call is the displaying of 10 images. The second call mostly serves to assist the displaying of the ten images, meaning that the first call would not be able to work without the second.



