The front end of an exam timetable scheduling system


In large tertiary institutions ,scheduling can be a cumbersome task. The large number of students, courses and the sheer diversity characteristic of cosmopolitan institutions can make the task of scheduling exams more than trivial. The difficulty of this task, traditionally done manually by a team of tireless employees in the 'examination board', is worsened by among other factors:cross faculty students and practical limitations on the number of exam sessions available, venues, the existence of religious and public holidays and the likes.

This problem can be solved to a large extent by a well known computer science algorithm called Graph Coloring. With vertices of the graph represented by Courses and the weight of the edges between them being the number of students two courses share, the graph colouring algorithm aims to provide a colour to each vertex such that no two adjacent vertices have the same colour.

This project is largely split into two sections,the front end and the back end.

The front end is responsible for the appearance and user interface of the system.  The user uploads the csv file using the front end interface and the csv files are sent to the back end where the actual timetable scheduling is done. The timetable that is generated in the back end and is displayed through the front end in a format that is more readable and understandable for the user. The user is able to see the timetable in different views, provided by the front end. The front end is mainly responsible for providing an interface for the user to communicate with the scheduler system.

The csv files that the user uploads are:

1. A registration csv file that lists a student by ID and all the courses each student is registered for
2. A courses file that provides a list of all the courses offered by the university and their respective exams.

At a high level the front-end will,in end,be able to perform the following tasks:

- Allow the user to upload the two csv files through buttons
- Allow the user to click a "Generate" button that will display the generated timetable 
- Allow the user to specify their own clash parameter(number of students) that defines a clash 
- Allow the user to enter a student number and then retrieve and display a timetable for that particular student
- As a user I should be able to Merge "the same" courses with different names and split courses.
- Retrieve the dates of a set of exams that are specified by the user
- Display all courses that interact with a certain course 

Technology

The interface is created using react.js
Express.js is used for middleware