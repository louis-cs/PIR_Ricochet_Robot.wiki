# Welcome to the PIR Ricochet Robot wiki!

The point of this project is to develop and improve on existing AI solvers for the game ricochet robots. It is part of the PIR (Research Initiation Project) delivered by INSA Toulouse in its 4th year of the Electrical and Computer Science Department.

## Members

The team is comprised of 7 INSA Toulouse students in the year 4IR-I

1. [Marc Auban](https://github.com/MarcAuban)
2. [Adrien Benard](https://github.com/AdrienBenard)
3. [Louis Chauvet-Smart](https://github.com/louis-cs)
4. [Charles Dubois](https://github.com/thefalconone)
5. [Jean-Baptiste Jehannin](http://github.com/Arkelstorp)
5. [Lucas Molenda](https://github.com/Rhadamanth)
6. [Arnaud Prieu](https://github.com/Shoarzi)

While the original project was to use the website [Robot Reboot](http://www.robotreboot.com/challenge) to train and test, as it gives us both a simple way to generate puzzles, and keeps highscores to test the performance of our solver. We however decided to develop our own game in Java, as it gives us more control over tests and performance measurements.

## Project Schedule


This project will be organized following a weekly schedule, with at least a meeting per week where progress will be shared and new tasks will be assigned.

| Date          | To do         | Actually done |  Deadlines  |
| ------------- | ------------- | ------------- | ----------- |
| 03/02      | Conception : which language to use, robot reboot API utilization, project framework creation     | Chose Java because of GUI elements, decided to generate boards rather than use robot reboot website, created maven-based project and started board generation classes |   |
| 10/02      | Have everyone use maven, Advance gameboard and gameboard UI    | Done  |   |
| 17/02      | Holidays      | Refactored code to have a more intuitive and efficient object-orientated design  |   |
| 24/02      | Charles, Marc: Finish gameboard generation. Louis, Arnaud, JB: create a GUI to display the gameboard. Lucas, Adrien: Alternative, optimized gameboard   | Finished gameboard generation, un-interactive gameboard GUI, abstracted gameboard and created alternative optimized gameboard  |   |
| 02/03      |       |   |   |
| 09/03      |   Week off    |   |   |
| 16/03      |   Finalize UI, generate gameboard from the boards given in the physical game, create data structures for tree searches, start the report.    | Total UI overhaul by Charles and Marc using JavaFX rather than Swing components, [Breadth-first and best first](https://github.com/louis-cs/PIR_Ricochet_Robot/wiki/R%C3%A9sultats-tree-search) (using heuristics based on getting closer to goal) algorithms, Gameboard generation based on physical game  |   |
| 23/03      |  Arnaud, JB: heuristics improvements. Louis, Charles, Marc: metrics for performance evaluation. Coverage tests. Start report     |   | Feedback on sources by BibINSA, start of project report writing |
| 30/03      |       |   |   |
| 06/04      |       |   |   |
| 13/04      |       |   |   |
| 20/04      |       |   |   |
| 27/04      |       |   |   |
| 04/05      |       |   |   |
| 11/05      |       |   | 13/05/2020 : report submission deadline |
| 18/05      |       ||  |
| 25/05      |       || 22/05/2020 : final presentation |