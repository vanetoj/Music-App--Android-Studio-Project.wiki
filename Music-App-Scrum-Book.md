“Learn the Notes 
Music App”
		Android App

  



Vania Todorova 
                                 University of Missouri- Kansas City








Table of Contents

Vision Statement ………………………………………………………………………………………………3
Requirements…………………………………………………………………………………………………….4
	Product Backlog………………………………………………………………………………………………………….5
Sprint#1……………………………………………………………………………………………………………. 6
Review……………………………………………………………………………………………………………………………………6
Retrospective…………………………………………………………………………………………………………………………6
Sprint#2……………………………………………………………………………………………………………. 7
Review……………………………………………………………………………………………………………………………………7
Retrospective…………………………………………………………………………………………………………………………7
Sprint#3……………………………………………………………………………………………………………. 8
Review……………………………………………………………………………………………………………………………………8
Retrospective………………………………………………………………………………………………………………………….8
Sprint#4……………………………………………………………………………………………………………. 9
Review……………………………………………………………………………………………………………………………………9
Retrospective…………………………………………………………………………………………………………………………9
Sprint#5…………………………………………………………………………………………………………….10
Review…………………………………………………………………………………………………………………………………..10
Retrospective…………………………………………………………………………………………………………………………10
Sprint#6……………………………………………………………………………………………..11
Review……………………………………………………………………………………………………………………………………11
Retrospective………………………………………………………………………………………………………………………….11
				Vision Statement
The app is going to teach beginner music students the music notes. It will show the user a note and the user will see all of the music alphabet to choose their answer from. If the answer is correct it will indicate that and vice versa. It will have a choice of G and F clefs. Added features may include key identification on the piano whereas the app will show a key on the piano and the user will have to identify it. I can also add a feature to keep track of the stats and show the student their progress (for example- are they getting more correct answers per day etc.). In the future an interval and chord identification can be added. The app will play an interval and the user will have a choice to answer which interval it is. The same can be done with chords and the user can answer the type of chord and its inversion.
















        
Requirements

 
Actor
Goal
Note to be identified  
Implement cards that randomly show different notes 
Answers for the note to be identified 
Implement 7 buttons for the different answer options 
Produce stats
Create SQLite to save the answers. Query from the database the statistics
Identify interval 
Implement a music player to randomly play different intervals 
Answer to interval question 
Implement answer buttons for the 11 different intervals 
Identify chords
Implement a music player that randomly plays different types of chords and their inversion
Answer template for chords
Have buttons for the 4 different types of chords

















                                                                           





       
Product Backlog


Story ID
Story
Story Points
(in est. hours)
Priority
Status
1
Show the possible button- answers from the music alphabet each time 
3
1
done
2
Add images above the buttons 
6
1
done
3
Randomize the appearance of each image after a correct answer. Implement a while loop randomization after each correct answer and implement some way of showing the user its correct or not. For example, make the screen background red if wrong or green if correct
10
1

4
Implement a menu bar to show what future implementations will include . Clarify how to know the answer is correct or not with the modified implementation of the randomized images . Make a better connection between first and second activity 
15
1

                      










Sprint #1

Sprint Backlog

Story ID
Story / Task
Estimated
Hours
Actual
Hours
1
 Implement buttons that notes to the user                               
10 
3
2
Test the implementation 
3
1




















                                                                                  
Review 
I added buttons for the notes A-G so that they can be shown to the user for possible answers
Retrospective             

					 

Sprint #2
             

Story ID
Story / Task
Estimated
Hours
Actual
Hours
1
 Implement note images for the user to see                               
10 
8
2
Test the implementation 
3
2























Review 
I added images for the notes A-G next so that they can be shown to the user for possible answers. I also put the buttons underneath each image

Retrospective     




Sprint #3
Story ID
Story / Task
Estimated
Hours
Actual
Hours
1
 Implement note images for the user to see                               
10 
8
2
Test the implementation 
3
2
3
Implement while loop to randomize the appearance of the images 
5

4 
Build the Interface
7
















Review I m struggling to find a way to randomize the images in the java code. I did the interface in the xlm code a row of buttons and then a column because I thought it would be easier to reach the thumbs this way with the thumb
Retrospective     I have played with different lay outs of buttons, with different background colors and I think I have found some solutions but may change them later




Sprint #4
Story ID
Story / Task
Estimated
Hours
Actual
Hours
1
 Improve the image randomization                              
10
5
2
Test the implementation 
1
1
3
Improve the interface, use more colors , try different shapes for buttons as well as play with positioning of buttons and images . Connect first and second activity.
10
15



















Review 
The app is showing the different images but is not randomizing them . I changed some of the background colors for the interface. 
Retrospective 
I really need to find more ways to connect the buttons with the different activities in the app


Sprint #5
Story ID
Story / Task
Estimated
Hours
Actual
Hours
1
 Improve the image randomization                              
10
5
2
Test the implementation 
1
1
3
Improve the interface, use more colors , try different shapes for buttons as well as play with positioning of buttons and images . Connect first and second activity.
10
15

















Review 
I finally succeeded to implement well the randomization of the images from drawable. However that interferes with the interface that shows a note and the 7 buttons with the names of the notes bellow so I m to figure out that last step on how to have the “show me notes” button that triggers randomization and the rest of the buttons on the same page and continue to improve the interface. 
Retrospective 
It is hard to manipulate back end operations with front end images. I had to create an extra statement to not repeat the last image unless prompted to in case of a mistake . Setting up dimensions for the various parts of the app- images and buttons has been a challenge too. I also realized I need to create a second activity that gets triggered from “show me notes” button. So I did some work on it but its not finished yet.



Sprint #6

Sprint Backlog

Story ID
Story / Task
Estimated
Hours
Actual
Hours
1
 Connect First activity with Second Activity through a button                  
10
6
2
Test the implementation 
3
1
3
Make sure the buttons work and its randomizing Images- works!!
10
5
















                                                                                  
Review 
I evolved the 2 separate projects that I had into 1. Meaning I connected the first activity with the second. I Also had the UI screen and connected it to the randomizing screen or simply used the “show me notes” button in the Ui screen with the buttons and it’s randomizing images there as well as showing correct or incorrect answers. Exciting ! 
Retrospective             
Its been a really tough process to understand how to go from one screen to another and use the “intent” method . Understanding what the toast does was also crucial so that the user knows if they correctly guessed or not. I would love to put a toolbox bar on the front page as I m planning to expand the app and add interval and chord recognition. 