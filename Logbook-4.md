# CO550 Logbook 4 (20%)

## Question 1 (4 marks) Scaffolding
 
Research and explain what ASP.NET Scaffolding is and why it is useful

ASP.NET Scaffolding is a code generation framework for ASP.NET Web applications that allows developers to quickly generate views and controllers based on the model present in the application. Using scaffolding, code-free views can be created, saving considerable amounts of time.

## Task 2 (8 marks) – Showing Related Data

[Part 2, Razor Pages Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/crud?view=aspnetcore-6.0)     
[Part 2, MVC Contoso](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/crud?view=aspnetcore-6.0)

Modify the Student Details page so that it shows the student details together with
their enrolled course details on the one page/view

[Link to Code](https://github.com/sambaker149/RazorContoso)

![Screenshot of Enhanced Details View](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/EnrollmentsDetails.png)

## Question 3 (4 marks) Overposting

Explain what over posting is and how to protect against it.

Over-posting is is an attack used on websites that involve some sort of model-binding to a request. It is used to set values on the server that a developer did not expect to be set. These can be prevented using BindAttribute in the methods, or by using [Editable] or [BindNever] in the Models.

## Task 4 (20 marks) – Sort and Filter

Complete all the steps outlined on the ASP.NET Contoso tutorial third step here: (you can choose MVC or Razor Pages)

Provide evidence for the following in the form of screenshots:

-	Sorting students
-	Searching or filtering students
-	Paging the student results
-	Student statistics page

[Link to Code](https://github.com/sambaker149/RazorContoso)

![Sort By Name](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/FilterByName.png)
![Sort By Enrollment Date](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/FilterByEnrollment.png)
![Search By Name](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/SearchName.png)
![Student Statistics](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/StudentBody.png)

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

[Link to Code](https://github.com/sambaker149/RazorContoso)

![Database Dropped](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/drop-database.png)
![Initial Migration](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/add-migration.png)
![Data Annotations](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/Data%20Annotations.png)
![Invisible Times](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/Student%20listings.png)
![Client Side Validation](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/Client%20side%20validation.png)
![Drop and Recreate Database](https://github.com/sambaker149/RazorContoso/blob/master/wwwroot/Screenshots/drop%20and%20recreate.png)
