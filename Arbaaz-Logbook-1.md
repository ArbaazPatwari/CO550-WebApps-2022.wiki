# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What is commit, push and pull
3. What is clone
4. What is branching
5. What is a pull request
6. What is an Issue

### *Answer 1*

[
1. Git is a Distributed Version Control System, which manages the complete file history of all source code in a repository. It tracks changes in code over time, which allows developers to work on previous or current versions. This may help in fixing bugs for systems using different versions of a software, or test code features in an isolated environment, without having to rewrite large chunks of code from the codebase.

2. A commit is a recording of a change to one or more files after editing. Once a commit has been made, Git assigns a unique ID that identifies when changes were made, by which user, and which parts of the code were changed. A push is a command that uploads committed changes of a file from a local repository into a remote repository. This will make sure that both repositories that include this code will be up to date. A push can only be triggered once a commit has been made. A pull command is used to fetch and download code from a remote repository, updating the local repository code so that it is matching. This pull command comprises of a git fetch (where the files will be committed and downloaded from a remote repository), and git merge (where code will combine code differences into a single branch).

3. A Git clone command targets an existing repository to create a copy repository (known as a clone) in a new directory, at another location. This allows developers to work on the codebase safely and privately, without making unnecessary changes to the master/ working branch.

4. A branch in Git is a pointer to a snapshot of code changes, separated from the master branch and allows for an independent copy of code within the same repository. This is typically done to separate working environments between stages of development of a software or program, e.g., a feature branch will be made so features can be added and tested before they are added to the main branch of code for usage.

5. A pull request is a method that allows developers to notify others that personal changes to the code have been made and committed. Once a pull request is opened, a discussion and review follows - describing the changes made and if follow-up commits are required before the code is merged into the base branch. This is done to prevent unstable code from being produced, for all collaborators and users.

6. An issue is a feature of GitHub that allows collaborators to post feedback about bugs or improvements to the code in a repository. It allows 'assignees' to be selected to work on the issue; additionally, labels can be assigned to categories the issue as a bug or enhancement regarding the code.

]

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

### *Answer 2*

[

Minification is the process of compressing any unnecessary characters or data in markup or scripts to enable the code to execute faster, decreasing bandwidth usage and loading times. The minified file size may be reduced up to 60%; while functionality remains the same, it is no longer human readable (very difficult to read).

]

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

### *Answer 3*

[

Bootstrap is a CSS framework that allows web developers to build responsive and mobile-first websites conveniently. It features components and functions built with HTML, CSS, JavaScript, and these can be imported from a local precompile version, or delivered by a CDN through a JavaScript link. It is supported on major browsers such as Chrome, Firefox, Edge. It is useful for building web interface layouts because it offers preconfigured components such as navbars, forms, buttons, carousels, and other design templates that would take too long to code manually. Its responsive grid and images are good for displaying content proportionally, depending on the screen size, ensuring good visibility on any device. The Bootstrap grid is also uses a 12-column system to organise content across a page. 

]

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

### *Answer 4*

[

It would not be advantageous because it would take a lot of time to code and develop a fully custom login system - this increases development time and raises the potential to become outdated or unpopular as other systems are favoured first. Visual Studio offers template projects such as Web Form and MVC Web Application, and there is an API called Identity for ASP.NET Core to handle authentication and profile data.

]

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```
### *Answer 5*

[

The question mark in the following declaration means [nullable type](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-value-types). This allows a data type's value to be set to a special value of null. This can be useful when incoming data from a file or database provides a null value rather than the specific data type (e.g., a value is undefined or missing), which could then be used to execute a different function. 

]

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with html in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependency Injection

### *Answer 6*

[

1. [MVC](https://developer.mozilla.org/en-US/docs/Glossary/MVC) is a design pattern in software that is used to implement user interfaces, data, and controlling logic. It provides the principle of 'separation of concerns' - this means that the code is easier to maintain because it is managed by different services (quicker to test and reduced risk of errors). The Model manages data and business logic. It will interact with a database to handle validation, saving, updating entries. The View handles the display of data (presentation), and user interaction. It will change the appearance of a page based on model data the controller sends it, and will return it to the controller for delivery to the user when they request data from the application. The Controller routes commands to both the model and view. It will send commands to update the model's state, and to the view to change the presentation.

2. Razor is a markup syntax that allows the embedding of server-based code (like C#) into web pages. It will evaluate C# expressions where the @ symbol is present and render them in HTML. C# code can be embedded with the @ symbol followed by { } symbols storing some code. When a @ symbol is followed by a [Razor reserved keyword](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/razor?view=aspnetcore-6.0#razor-reserved-keywords), Razor-specific markup will be available, otherwise plain HTML will be used with Razer code.

3. The [Model-View-ViewModel](https://www.guru99.com/mvc-vs-mvvm.html) is a design pattern that Razor Pages operates by. It includes the model and controller code within the Razor Page to make an MVVM framework - enabling two way data binding and separation of concerns. It is similar to MVC, but the controller is the entry point to the application in MVC, while it is the View in MVVM. MVVM is also easy to test.

4. [Dependency injection](https://www.tutorialsteacher.com/ioc/dependency-injection) is a design pattern used to implement Inversion of Control (IoC) - where classes are loosely coupled and this makes the code easier to maintain and test. It allows the creation of dependent objects outside of the class so that methods can be tested but won't affect real data like some stored in a database.

]