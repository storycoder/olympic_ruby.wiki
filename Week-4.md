# Agenda
* Review
* Work on Codecademy
* Rock, Paper, Scissors

#Recap
Today we did a quick review of our work together the previous week writing requirements for our game and then worked together through Code Academy and then we built a working version of Rock, Paper, Scissors. 

##Codeacademy

I've looked at the tracking and I've noticed that many of you have not completed past Unit 2. Do you have any questions? If so, bring them with you to class Monday or post them to the [Google Forum](https://groups.google.com/forum/#!forum/olympic-ruby-on-rails).  At this point we'd like you to be completed through Unit 5 by Monday.

##Rock, Paper, Scissors

[Here](https://github.com/storycoder/olympic_ruby/blob/5e7bf636371c45fa6d05a47e1fb72957ff28e692/class_rps_game.rb) is our code so far.

It's still needs work at this point. But so far it now asks a user his/her name, prompts the user to enter "rock", "paper" or "scissors", competes with the user, and keeps score through possible outcomes. 

Specifically, we made three improvements to our code. First, we used a [Google search](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=randomly%20access%20array%20ruby) and [Ruby-Docs](http://ruby-doc.org/core-2.2.0/Array.html#method-i-sample) to get the proper ```.sample``` method in order to randomly access the ```comp_choices``` array.

Next we applied a series of ```if```, ```elsif``` conditional statements that ordered possible outcomes into an algorithm. 

Finally, we created a scoring system via the ```player_score``` and ```comp_score``` counter variables. Winners have 1 point added to their tally via ```comp_score += 1``` or ```player_score += 1``` code at the end the each elsif statement that determined a winner. 