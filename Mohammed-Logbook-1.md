# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?
2. What are commit, push and pull
3. What is a clone
4. What is branching
5. What is a pull request
6. What is an Issue

Answers

1. Git is open-source software that allows version control over files in a repository. If changes are made Git tracks them, and this software enables multiple developers to work on the same code at once. 

2. Commit is if any changes happen to files it will record the changes. If a commit has been made Git will give you an identifier that will help you to recognize the differences. A push is a button that uploads your work or files to a local or private repository. A push is a command that can and will only work once the commit stage is done. The pull command is used to grab code from a remote repository and you can download the same code to the local repository and saves the changes that have been made.

3. A Git clone is a certain order that is used to copy an entire repository and make a copy of it completely as well as save the changes (this is known as a clone), this allows the developers or anyone else to make changes without doing anything to the master repository. 

4. Branching in git is making a new version of the code that is separate from the main branch which allows development in a separate independent environment, this is used to prevent faulty code from affecting the main software and producing bugs across the entire code base.  

5. A pull request is a notification for the other developers to acknowledge that changes to the repository have been made and should be pulled as well as merged 

6. A Git issue is a tracking tool that works with your GitHub repository. 

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

[In order to make the code run more quickly and reduce bandwidth usage and loading times, minification involves compressing any extraneous characters or data in markup or scripts. Although functionality is maintained, however, it is extremely difficult to read]

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

[A CSS framework called Bootstrap makes it simple for web designers to create responsive and mobile-first websites. It includes elements and operations created with HTML and other languages which can be exported from a personal version and a link from certain languages. Modern browsers all support it and it provides preset elements like forms, buttons, and other design patterns which would require a lot of time to manually code, it is useful when designing web interface layouts. Depending on the size of the screen, its responsive grid and pictures are good at showing material proportionally, guaranteeing better views on any device. ]

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

[As it would take a lot of time to develop and construct a fully customized login system, it would not be beneficial. This would slow down progress and increase the likelihood that other systems would be preferred before it, which would make it outdated or unpopular. The Web Form and MVC Web Application template projects are provided in Visual Studio.]

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

[The following declaration's question mark denotes a nullable type. This enables the outstanding value of null to be assigned as the value of a data type. When incoming data from a file or database returns a null value rather than the intended data type (for example, when a value is undefined or absent), this might be helpful since it allows for the execution of an alternative function.]

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with HTML in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependency Injection

[
1. A data model, presentation information, and control information must all be included in an application, according to the Model View Controller (MVC) design pattern. Each of them needs to be divided into separate items in order to follow the pattern. Despite the fact it isn't for complete applications, MVC is more of an example application. A view is a software class that includes a template and data form and generates a response for the browser in the context of a Model View Controller (MVC) architecture. Data is received from the MVC Controller and packaged before being presented to the browser for display. According to the front controller design pattern, each request for a resource in an application will first be handled by one handler before being forwarded to the handler who is most suited to handle that particular sort of request. Other helpers may be employed by the front controller to complete the dispatching mechanism.

2. The suggested framework for cross-platform server-side HTML generation is Razor Pages. In order to create dynamic content for browsers, Razor Pages takes use of the well-liked C# programming language for server-side development and the simple-to-learn Razor templating syntax.

3. Applications using the MVVM design have the presentation and model on the same layer. It is widely used in WPF, the creation of mobile applications, and some JavaScript frameworks. The display is automatically updated to reflect changes to the underlying model is one of MVVM's key features.

4. Programming technique called Dependency Injection (DI) makes a class independent of its inputs. Directly shake - up objects within the class limits the class's flexibility because it ties the class to specific objects and prevents changing the instantiation later on without affecting the class.
] 
