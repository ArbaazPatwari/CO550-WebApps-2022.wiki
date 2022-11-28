# CO550 LogBook 4 (25%)
## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

### Answer 1

[

[Scaffolding](https://learn.microsoft.com/en-us/aspnet/visual-studio/overview/2013/aspnet-scaffolding-overview) is a framework for generating code in ASP.NET MVC and Web applications. It generates code via Entity Framework for CRUD operations to interact with a database. It is useful because it can reduce the amount of time to develop apps with databases in a project because it removes the need to manually query data. Basic views are also created that instantly show the interface of the app. It adds convenience for developing in ASP.NET because the tools are already installed and this can simplify the development process of an app. 

]

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT YOUR SCREENSHOT HERE]

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

### Answer 3

[

[Over posting](https://andrewlock.net/preventing-mass-assignment-or-over-posting-in-asp-net-core/) (known as mass assignment) is a type of attack used on websites where the HTTP request is altered with model-binding statements. It is a type of injection that allows a bad actor to exploit the model of a web app with unexpected values; this can grant unauthorised access to CRUD operations on the site (as an administrator), or a premium [subscription](https://blog.pentesteracademy.com/hunting-for-mass-assignment-56ed73095eda) for example.

]

## Task 4 (20 marks) – Sort, Filter 

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[INSERT LINKT TO YOUR CODE REPOSITORY HERE] [INSERT SCREENSHOTS HERE]

## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created

[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model
-	Show that times are no longer visible on the Student listings for “Enrollment date”
-	Show client-side validation working on the Create New Student page
-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach


[INSERT SCREENSHOTS FOR EACH POINT ABOVE]
