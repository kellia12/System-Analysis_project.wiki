<!-- this is a comment: anything between a "not arrow" and "end arrow" don't show up but exist" -->
<!-- Show how to build a heading and add the headers for the design -->
<!-- the *** = add a horizontal line to split these up -->
# This is an example of a design artifact for wireframes, class diagrams, and to be used for other artifacts.

***

<!-- Heading one contains the initial wireframe, you add heading using "#" at the start of the line or the "h1" to "h3" above -->
<!-- # = heading number (so ### = h3) -->
# Initial Wireframe sketch
Below is a draft sketch of the UI (wireframe mockup):
<!-- We'll link to our diagram in the diagrams folder within our repository -->
![IMG_4310](https://github.com/kellia12/System-Analysis_project/assets/70824818/d9e15b7f-f103-41d3-99f8-005675e37c20)
<!-- ## = Heading 2 just like Word but made for websites to render -->
<!-- using 1. and then each other number sets up a numbered list (use * for bullet-points) -->
## List of essential functions
The essential function of the academic and plan of study pages is to allow a students to see an overview of the courses for their major for the 4 years and some career path they can take with chosen major.
1. Homepage- this the landing page which can be used by new or returning students, it has direct links to apply and scheduling a tour of the school which can be friendly to new students on the page. 
2. Academic page: this page show all the programs at school, give options to look at majors, minors, certificates, dual degrees and grad options. 
3. Accounting: this page comes after choosing your major, I chose accounting, and it gives an overview of what acounting entails, some career paths if you study it and some credential you can get for this major.
4. Required courses: this page shows some classes that are required for your major how they go in order.

<!-- Now we'll add the issues from web to mobile: underscore (_) = italic whatever between, double (__) = bold it or just use the menu -->
## Changes made to convert functions
All the pages, we change all the pages due to the different screen size, they can now all be accessed from a drop down menu on the left side.

Academics page: we moved it to the drop down menu on the left, it has a dropdown menu to give the user more options on what they can choose.


The required courses: we choose put all the courses on the page instead of downloading the document to view them.

<!-- finally we'll add the removed items -->
<!-- you can combine the 1. list with the * list to get sublists (use 4 spaces to denote the sublist) -->
## Pages with Items added or removed
Here we list any items removed due to space restrictions and why they were ("not an essential function")

<!-- see list (1.) new line then 4 spaces and * give you a sublist -->
1. Homepage
      * Due to the small screen size we kept the essential parts that would help students, parents and staff navigate the page easily 
2. Academics
      * To make it easier to maintain, the tab based menu was removed and replaced with a dropdown selector.
3. Plan of Study:
      * we put all the required courses on the website instead of having the user download the file to be able to view it.

No other items were removed from the initial mockup.

***

<!-- now you'll add your (draft) class diagram here with the sections referenced in class --> 
![IMG_4302](https://github.com/kellia12/System-Analysis_project/assets/70824818/54714e2f-59b8-487b-bad7-db097bfe74dd)
## Classes and Functions 
For the person diagram, I chose to put the university_id which everyone in the school has to access many things around school, I also put First name and last name which everyone in school has, additionally I added date of birth and address, these field will help you know the ages and the addresses each person around school has. 

For the student diagram, I put the enrollment_date field which is to show when a student enrolled in the school.
the major field show the academic interest the student chose when they came. 
the minor field shows a secondary academic interest the student has other than their main one.
the GPA field shows the overall academic performance of the student.
the year field show the current academic year they are in.

For the courses Table, I put the course_id which uniquely identifies each course a student has 
the course name field shows the name of the course that the student is taking
the credit hours shows the number of credit hours the course has.
the grade field shows the student grade of that class.

2. 
This part of OODA, breaking down a project into needed objects and functions helps with planning it helps you know the clear structure of the project and it also helps know which objects depend on each other. similarly, the Object oriented language focuses on the different items being manipulated which is good when you have different objects at the same time.
 
however it might not the best planning method when you have a small project that doesn't need detailed sections which is what OODA does.
