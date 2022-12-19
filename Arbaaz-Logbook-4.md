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

[Link to Repository with MVC code part 2](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2)

Task 2 features - I could not get the app to display course and grade information after testing it in multiple repositories. Sometimes the code failed to run. I kept getting database errors and values which could not be found in the Student and Course Models with the Students Controller. 

![Screenshot One](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-one.png)

![Screenshot Two](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-two.png)

![Screenshot Three](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-three.png)

(Update) After some assistance by a lecturer, it appears that there were a couple of errors that prevented the proper functioning of showing related data above. I had defined CourseCode in the Course model, along with Enrollments but not in the seeded data. The database initialiser had to be refactored to only fail if some courses, enrollments, were added. Checks in the initialiser had to be added to prevent the removal and creation of course, student, enrollment data every time the program was closed.

![Screenshot Four](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-four.png) 

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

### Answer 3

[

[Over posting](https://andrewlock.net/preventing-mass-assignment-or-over-posting-in-asp-net-core/) (known as mass assignment) is a type of attack used on websites where the HTTP request is altered with model-binding statements. It is a type of injection that allows a bad actor to exploit the model of a web app with unexpected values; this can grant unauthorised access to CRUD operations on the site (as an administrator), or a premium [subscription](https://blog.pentesteracademy.com/hunting-for-mass-assignment-56ed73095eda) for example. This attack can be protected against in multiple ways. For example, [input validation](https://tyk.io/blog/res-owasp-api-security-6-mass-assignment/) can be specified which will limit the accepted data values accepted by a form. Another fix is by using a [View Model](https://learn.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0) (encapsulating the system), where the domain model will be altered by the action method during model binding, and the view model can display suitable data in the view. The [Bind] attribute can be specified on a method to only accept certain data as properties. The [BindNever] attribute will not allow certain object properties to be changed, which can be a solution.

]

## Task 4 (20 marks) – Sort, Filter 

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[Link to Repository with MVC code part 2](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2)

### Sort, filter - Sorting students

![Screenshot Five](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-five.png)

### Sort, filter - Search and filtering students

![Screenshot Six](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-six.png)

### Sort, filter - Paging the student results

![Screenshot Seven](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-seven.png)

### Sort, filter - Student statistics page

![Screenshot Eight](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-eight.png)

## Task 5 (20 marks) – Tutorial Work

[Complete the steps outlined on the ASP.NET Razor Pages tutorial – Part 4:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/migrations?view=aspnetcore-6.0&tabs=visual-studio)

•	Migrations
•	Create a complex data model

Provide evidence of the following in the form of screenshots:

Migrations:
-	Database successfully dropped
-	Initial migration successfully created

### Migrations - Database successfully dropped

![Screenshot Nine](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-nine.png)

### Migrations - Initial migration successfully created

I was not able to create an initial migration via command prompt using the tutorial because it said an existing migration was using that command. I think that an initial migration is always created due to the initialise method in DbInitialiser.

![Screenshot Ten](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-ten.png)

[Complex Data Models Part 5:](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/complex-data-model?view=aspnetcore-6.0&tabs=visual-studio)      
-	Demonstrate the addition of data annotations on the model
-	Show that times are no longer visible on the Student listings for “Enrollment date”
-	Show client-side validation working on the Create New Student page
-	Successfully create and apply a new database migration
-	Update existing entities and create all new entities specified in tutorial
-	Seed the database with new data, create a new migration and apply it using the “Drop and Re-create database” approach

### Complex data model - Data Annotations

![Screenshot 11](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-eleven.png)

### Complex data model - Times not visible for Enrollment Date

![Screenshot 12](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-twelve.png)

### Complex data model - Character limit validation on names

I have an error where I cannot create a new student from this page, though. The character limit is set to 30, with a minimum of 2. The input fields for first name and surname also restrict the text to start with a capital letter using a regular expression.
![Screenshot thirteen](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-thirteen.png)

### Create and apply new database migration

![Screenshot fourteen](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-fourteen.png) 

### Complex data model - Error updating existing entities and creating new entities

I could not successfully add new entities specified in the tutorial because of errors in the DbInitialiser, I tried to format the classes similar to the previous Course, Enrollment, Student, but I kept getting a CS0103 error where object names for course and instructor were not existing in the current context. I then copied the style from the Microsoft Learn tutorial but had database errors trying to change my models and classes.
![Screenshot Fifteen](https://github.com/ArbaazPatwari/CO550-MVC-Contoso-P2/blob/master/ASP_MVC_Contoso/Testing/screenshot-fifteen.png)



