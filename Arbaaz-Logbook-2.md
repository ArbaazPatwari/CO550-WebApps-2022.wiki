# CO550 LogBook 2 (20%)

## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 

[Link to Repository with Web Forms Code](https://github.com/ArbaazPatwari/CO550-RP-WebForms)

Task 1 features - Razor Pages code is able to accept only a valid email address and display a suitable error message if name input is blank.   

### Screenshot 1 - Created Web Forms program

![Screenshot 1](https://github.com/ArbaazPatwari/CO550-RP-WebForms/blob/master/web-forms/Testing/screenshot-one.png)

### Screenshot 2 - Requires name value

![Screenshot 2](https://github.com/ArbaazPatwari/CO550-RP-WebForms/blob/master/web-forms/Testing/screenshot-two.png)

### Screenshot 3 - Requires email address value

![Screenshot 3](https://github.com/ArbaazPatwari/CO550-RP-WebForms/blob/master/web-forms/Testing/screenshot-three.png)

### Screenshot 4 - Email address requires proper formatting

![Screenshot 4](https://github.com/ArbaazPatwari/CO550-RP-WebForms/blob/master/web-forms/Testing/screenshot-four.png)

### Screenshot 5 - Updated name upon form completion

![Screenshot 5](https://github.com/ArbaazPatwari/CO550-RP-WebForms/blob/master/web-forms/Testing/screenshot-five.png)

### Screenshot 6 - Example 'Hello World' code

Below is some Hello World test code from Unit 2 Slide

![Screenshot 6](https://github.com/ArbaazPatwari/CO550-RP-WebForms/blob/master/web-forms/Testing/screenshot-six.png)

## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

[Link to repository with Currency Convertor Code](https://github.com/ArbaazPatwari/CO550-RP-CurrencyConvertor) 

Task 2 features - Razor Pages code accepts a decimal number for Pounds in the input field and converts it to a Euro value using a hard-coded exchange rate. It is accurate to 2 decimal places, and can return nothing if the input entered is blank. 

### Screenshot 1 - Created Currency Convertor program

![Screenshot 1](https://github.com/ArbaazPatwari/CO550-RP-CurrencyConvertor/blob/master/currency-converter/Testing/screenshot-one.png)

### Screenshot 2 - GBP value can be converted into a Euro value

![Screenshot 2](https://github.com/ArbaazPatwari/CO550-RP-CurrencyConvertor/blob/master/currency-converter/Testing/screenshot-two.png)

### Screenshot 3 - Null value is ignored

![Screenshot 3](https://github.com/ArbaazPatwari/CO550-RP-CurrencyConvertor/blob/master/currency-converter/Testing/screenshot-three.png)

### Screenshot 4 - Accuracy to two decimal places

![Screenshot 4](https://github.com/ArbaazPatwari/CO550-RP-CurrencyConvertor/blob/master/currency-converter/Testing/screenshot-four.png)

### Screenshot 5 - Input field also updates along with output

![Screenshot 5](https://github.com/ArbaazPatwari/CO550-RP-CurrencyConvertor/blob/master/currency-converter/Testing/screenshot-five.png)

## Question 3 (2 marks)

Explain the difference between client-side code and server-side code.

### *Answer 3*

[

[Client-side code](https://www.lytics.com/blog/client-side-vs-server-side-everything-you-need-to-know/#:~:text=So%20client%20side%20scripting%20runs,response%20to%20the%20client%20device.) is code that specifically runs and executes on a client computer (that requests an internet/web service from a server). Some examples of client-side coding languages are HTML, CSS, JavaScript. For example, web pages are rendered in the browser using these client-side languages to display information to the user in a human readable and graphic way. On the other hand, server-side code specifically runs and executes on a server that provides services and data to a client computer that requests it. Some examples of server-side coding languages are PHP, Java, C#. For example, information like stock levels stored in a database can be retrieved and outputted into a web app or site without an end user controlling the stored data (without authorisation) for security and privacy purposes.

]

## Question 4 (2 marks)

What is the purpose of a database in a web application?

### *Answer 4*

[

[Databases](https://zenkit.com/en/blog/everything-you-need-to-know-about-web-databases/#:~:text=As%20mentioned%2C%20web%20databases%20can,for%20a%20home%20inventory%20list.) are used in web apps to store information in an organised way. This information can be retrieved by a controller in MVC or ViewModel in MVVM 
design patterns to show up to date information to the user regarding their input like a search query (e.g., numerical value) or buying a product (e.g., current stock level). Code can be written to change the behaviour of the application like with polymorphism if certain data is available or not in the database.

]
