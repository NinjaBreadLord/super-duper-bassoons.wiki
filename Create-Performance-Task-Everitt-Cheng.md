## 1 - Create Task Code
* [Link to create task code](https://drive.google.com/file/d/1dWEGXXzxFfDThQ_-gXTP137r3wyzYbfc/view?usp=sharing)

## 2 - Create Task Video
* [Link to create task video](https://youtu.be/i6F4AX4_cSk)

## 3 - Create Task Write Up
3ai. The overall purpose of this program is to work as a checkout system for our PBL, it allows the user to test different prices of teas and add them together to verify the prices and see if there is a coupon, similar to a calculator.

3aii. The user enters a name of tea shown from the table provided on the site, and can add as many as they want. The program adds that If the order is over $85 a 20% off coupon will be applied.

3aiii. You input the values represented in the table (names of teas) separated by commas. Then this is taken and calculated to a sum of all items and outputted as a total price with a discount text added as well if applied.

3bi. Data in a list(dictionary)

```
 const dict = {
         'Fu Shou Shan': 39.00,
         'Formosa Red': 32.00,
         'Cloud and Mist': 22.00,
         'Xin Gong Yi': 21.00,
         'Native Cultivar Reserve': 44.00
     };
```

3bii. Data from list being outputted into a total sum
```
            var jdiv = document.createElement("div");
            jdiv.className = "row";
            jdiv.innerHTML = j + " - $" + dict[j];
            outputdiv.appendChild(jdiv);
 
            total += dict[j];
```

3biii. Used a dictionary as one of our lists

3biv. A dictionary is a list that contains values that coordinate to a key defined within the dictionary. For our list, the keys(name of the teas) correlate to the value(price of the teas). 

3bv. This dictionary contains information regarding the prices and names of the teas, and although it could be done without a dictionary, this would require much more code and become more tedious to manage rather than a dictionary. One way this could be done is by instead of a dictionary, you can create two arrays in which one contains the names and the other has the prices. From there you can set the values inside of the arrays to each other with the position of the arrays(array[(#)]), however this is extremely troublesome and can be easily done by just creating a dictionary. 

3ci. Findvalue procedure with parameter/input, 

```
 function findvalue(i) {
             //Sets the indexed strings from the array within a variable
             j = itemArray[i];
 
             //Creates bottom table for all items added from input bar
             var jdiv = document.createElement("div");
             jdiv.className = "row";
             jdiv.innerHTML = j + " - $" + dict[j];
             outputdiv.appendChild(jdiv);
 
             //Calls the dictionary and adds the values of each item from the dictionary to the total variable
             total += dict[j];
         };

```
3cii. Function called within a for loop 
     

```
    for (var i = 0; i < itemArray.length; i++) {
             findvalue(i);
         }
```

3ciii. The findvalue function creates a variable j and sets it to the position of a value in the itemArray, which is the user input. This j value is then used to refer to a dictionary which contains the prices, and then adds to the total. 

3civ. First a variable j is created, which is set the position of the itemarray with a number value defined by the input of the function. The itemarray is the user input split and formed prior to the function. From there the function creates a div HTML element added on to the page and this div is in rows, each row with the name(j) with the price(dict[j]). The dict[j] is added to the total price variable of all items. 

3di.
Called in a for loop so it is called for the length of array
```
for (var i = 0; i < itemArray.length; i++) {
            findvalue(i);
        }
```
Second call can also be the for loop again because this time the parameter for find value is different

3dii. 
The loop in javascript has to have an iterator, therefore being i in this case. For each call, we use the findvalue function with the parameter of the iterator, thus having it’s value constantly changing until it is greater than the length of the array. 

3diii.
All of the calls output the prices of the user input bar, and is added upon the total. The prices vary depending on what the user wants, so the result of the first and second call is not defined without knowing what the user wants in this case. 


