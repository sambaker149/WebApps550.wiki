# CO550 Logbook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

Git is a version-control system for tracking changes in files and coordinating work on these files amongst multiple people. A commit entails sending the latest changes in code to the repository. The push command is used to upload content from a local repository to a remote repository, and conversely, the pull command is used to download content from a remote repository to a local repository. Git clone is used to point to a specific repository and make a clone or copy of it in a new directory, or another location. Branching involves different versions of the same repository, known as branches, which serve as independent lines of development. A pull request allows one person to tell others the changes which they have pushed to a branch in a repository. An issue allows the user to track their work on the repository. 

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Minification is the process of removing all unnecessary characters from the source code, thus minimising code and markup in web pages and script files. Minification can drastically decrease loading times and bandwidth usage, improving the user experience.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is an open-source framework that can be easily modified according to individual project demands, but at the same time provides consistency throughout each project. Bootstrap has been built using the idea of 'mobile-first', therefore the responsive grid system divides the screen into 12 equal columns and accommodates elements according to the screen size, giving a mobile-friendly front-end, and means the web interface created is compatible across multiple devices. Bootstrap is also compatible across multiple internet browsers. The Bootstrap framework is a collection of CSS and JavaScript files, and features layout creation tools, classes for styling content, ready-made components, and utility classes.
 
## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

Building a user registration and login from scratch could entail the risk of errors being made in the code, potentially compromising the security of any web project using this, as well as the details stored within it. ASP.Net already has a membership provider included, which will have been tried and tested to avoid any security breaches etc. 

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

The question mark in the declaration indicates that the attribute, in this case, an integer, is a nullable value, meaning that specific attribute is not essential for the method to function correctly.

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with html in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependancy Injection

The Model acts as the centre of the web-based application, and represents the core information the application is being used to access and manipulate. The controller is responsible for controlling how a user interacts with the MCV application, and contains the flow control logic for an ASP.Net Application. The view is responsible for displaying the data using the model class object - these are rendered by the controller with one or more action methods, with the action method returning a different view, allowing the rendering of one or more views. Razor is a markup syntax that enables the embedding of server-based code into web pages using C#. It is a server-side markup language. Razor code blocks are always enclosed in @{ … }, inline expressions always start with @, and code statements always finish with a ;. Variables are declared with the keyword var. MVVM is a software architectural pattern facilitating the separation of the development of the front end from the development of the back end. Dependency injection is the process of supplying a resource that a given piece of code requires to perform the desired function. Dependencies are not 'hard-coded' into the implementation, so can change depending on how the environment changes.