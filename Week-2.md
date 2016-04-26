#Agenda
* Independent Learning in Codecademy Ruby Course. 
* Live Coding - start Rock, Paper Scissors game.

##Re-Cap

###Review
Today we first reviewed the basics of using a command terminal and text editor in the Cloud 9 environment: making a folder, moving into and out of a folder, creating a ruby file, programing inside that file with a text editor, and running the file in the command terminal. You can find a complete review of these steps [here](https://github.com/storycoder/olympic_ruby/wiki/Week-1#notes-from-live-work-in-cloud-9). 

###Codecademy
We spent time working on Codecademy as well. By next class, you should be caught up through Unit 3. 

###Rock, Paper Scissors
Finally we started building our Rock, Paper, Scissors game in Cloud 9. Before getting started, we went over a mathematical concept as it relates to programming languages called an **array**. [Here](http://ruby-doc.org/core-2.2.0/Array.html) is more on arrays. You will also encounter a section arrays in Unit 4 of Codecademy's Ruby course.

An array as it relates to Ruby and programming languages in general is a list of objects ordered by integer. In our game will be a user vs computer model. Therefore, we will need to program a way for the computer to store it's three potential choices of "rock", "paper", or "scissors". This is where the array will come in. We did not actually get to the array in our programming today, so for now I'll give you a general example of how it will be used. 

Here is an example of a stand-alone array with a string, number and boolean listed: ```["cat", 14, true]```
As variables are concerned, we've already learned that you can store strings (like **"string"**), numbers (like **23**), and booleans (like **true** or **false**). (IMPORTANT >> ) By using an array in your program, you can also store a list or an array of these three types of objects in any combination. Per my example above it will look similar to:

```my_variable = ["cat", 14, true]```

Going forward, our string for the computer's choice will only include the strings "rock", "paper", and "scissors", but this it's good to know that you can also store booleans and numbers inside and array. 

I also went over how to **access an object inside an array(This will be important to know going forward too)**. Remember how I defined it above as a list of objects ordered by integer. Without knowing how arrays work, it's logical to assume the first integer for cat is **1** followed by **2** for 14 and **3** for true, but as we learned in class that's now how arrays work. Rather the first number in ordering an array is 0. We will use ```my_variable``` above to demonstrate how this might work in a program. 

* If we want to print the "cat" string from ```my_variable```, we can add a line of code on the next line of our text editor that reads ```puts my_variable[0]```. When that program is run it simply executes those two lines of code, accessing ```cat``` from the array in the puts line and then ending itself. 

Once we learned about arrays, we got into the nitty gritty of coding. If you had trouble following in class or just want to follow up, **[here](https://github.com/storycoder/olympic_ruby/blob/c7663b73d16a3210672497e44310072d47fd6ca2/class_rps_game.rb)** is our code as of the end of our class. Please use this to check your work or to catch up.
Here is the logic we've built into our game so far(If you have a different logic for the order of this, you can change your program as long as it makes sense):

1. We first wanted the computer to properly greet the user and we accomplished this with the first four lines of code. Lines 2-5 asked for a first name, store said name as a string in a variable called ```player_name```, and the interpolated said variable into a puts statement as such: ```puts "Hi #{player_name}. Welcome to Rock, Paper, Scissors."```.

2. Then it was time to start playing the game and we did this by having the computer prompt the user to enter "rock", "paper", or "scissors" via a puts statement. We will learn later how to use conditional statements (``if``, ``elsif``, ``else``) to logically eliminate the possibility of any strings being accepted as part of play besides "rock", "paper", and "scissors". For now, we created a variable called ```player_choice``` that will store any string a user types. To test this, we created a test line ``puts player_choice`` to make sure our variable prints. 

3. Why ``player_choice.downcase!`` ? We'll get into this more next week. But the answer is based on the array variable we have not made and the case sensitivity of strings. In the world of strings, "rock" != "Rock". Rather "rock" = "rock" or "Rock" = "Rock". Therefore if we create an variable to store the array of possible computer answers in our game, their cases must match the cases of ``player_choice``. To solve this problem, we will store our cases in the array of possible computer answers as downcase and apply the ``.downcase!`` method to the ``player_choice`` variable. We will demonstrate why this is important next class when we get into conditional statements.

## Homework
Please complete all work in the Codecademy Ruby course through Unit 3. 

### Extra credit
We've been logically working through the steps needed to make our Rock, Paper, Scissors game work properly.
Can you come up with some of the steps on your own?
