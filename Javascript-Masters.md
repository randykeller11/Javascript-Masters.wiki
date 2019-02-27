
# Control Tiger Woods front 9 at Augusta by answering some tricky Javascript trivia!
##  How I started

I decided to build this game to practice my skills with application building. I started by watching five shot by shot videos of Tiger Woods playing in the masters and kept track of where he hit his shots. At first, I drew hole diagrams with all the shots then I looked to see which shots were hit in similar places. If there were shots hit in the same place with different outcomes I used those to create alternative scenarios for the game.
### Hole Diagram
![](https://i.imgur.com/bdHHvHI.jpg?1)

### Shot sequences
![](https://i.imgur.com/J5yVmmx.png)


I cut the videos into shot by shot clips using IMovie and from there I moved on to creating the trivia game. I made an array of questions and built a function called shufflePick() to refresh the questions for the player. shufflePick() essentially shuffles the array of questions and selects a question/answer pair along with three random answers. The four answers are randomly assigned to the buttons in the game and the process repeats every time the player presses next question.

### Diagram of UI/UX
![](https://i.imgur.com/ZPHEaJn.jpg)


The game functionality for the videos works by shifting through an array of objects each time a player presses the next button. The game has a step-variable that increments each time the player answers a question which moves them from array to array. Most holes consist of two arrays. A decider array which reads a players trivia score and determines their video sequence and a hole array which contains the corresponding videos.

### Diagram of Array 
For convenience the syntax I used for every shot clip was year-hole-shot. For example, 11-7-2 would be 2011 hole 7 shot 2. This array diagram has three potential shot sequences for the seventh hole. The decider function on the first shot checks the player trivia score to determine the track. If the first track is selected the array does not shift and 11-7-2 plays. Otherwise, the decider function shifts the array by 2 or 3 to get to the corresponding video. I created diagrams like this for every hole to keep track of how to sequence the arrays.
![](https://i.imgur.com/sjEj7ln.jpg?1)


Each object in the hole array also contains a function to increment the step counter variable and shift the array to the next object in the sequence. The process repeats again at the end of each hole until all nine holes are completed. I encourage everyone to look in the gamescopetester.js file for further explanation. I hope you enjoy playing the game and I am currently refactoring it to run on a node.js server. Currently, all the videos are loaded at once in the beginning so make sure the game is fully loaded before you start. Hit em' straight and go get that green jacket!!

Start the game by opening the index.html file

