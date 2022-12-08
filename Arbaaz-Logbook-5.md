# CO550 LogBook 5 (25%)

## Question 1 (4 marks) Blazor
 
Research and explain two advantages of using Blazor over ASP.NET MVC or Razor Pages

### Answer 1

[

One advantage of using [Blazor](https://iviewlabs.medium.com/4-benefits-of-using-blazor-framework-for-full-stack-web-apps-1203fac62506) over Razor Pages or ASP.NET MVC is its versatility in deployment. Its code for single page applications (SPA) can be executed either on the server or in the browser which may be useful in different scenarios. Code may be processed on the [server](https://learn.microsoft.com/en-us/aspnet/core/blazor/hosting-models?view=aspnetcore-7.0) to reduce bandwidth to the client, or may be processed offline in the browser due to unstable client connections to the server, for example. (The same .NET technology will be used, but Blazor Server and Blazor WebAssembly are the two distinct frameworks for code hosting on the server or client computer).

Another advantage of using Blazor over Razor Pages or AST.NET MVC is its extra functionality for client side applications (using Blazor WebAssembly). It is built like a Progressive Web App which benefits from features like running in an app window, working offline, utilising the full capabilities of client hardware. This can benefit developers who are testing the app's performance, or users who want a more reliable app experience.

]

## Task 2 (16 marks) – Blazor Components

Create a new Blazor Server project and add the following features.

You may use Products the same as those used in your team project.

1. A Product Model
2. A Product Service
3. A Product List Razor Component
4. A Product View Razor Component
5. A Shopping Cart Service
6. A Shopping Cart List Razor Component
7. A Shopping Item Razor Component
8. Increase/Decrease the quantities of a Shopping Cart Item

The products listed must be unique to yourself
1. Product List Screen Shot
2. Shopping Cart Screen Shot

[Link to Repository with Blazor Server code](https://github.com/ArbaazPatwari/CO550-Blazor-Shopping)

Task 2 features - A Blazor Server web app with models, services (including a product and cart service), components, and item quantity and cost tracking in the shopping cart. The app can add products to the shopping cart, increase and decrease each quantity and remove a product item entirely while cumulative costs and total amount are calculated. The app shows the amount of all items for each product in the shopping cart.

### Screenshot 1 - Blazor files like models, services, components

![Screenshot 1](https://github.com/ArbaazPatwari/CO550-Blazor-Shopping/blob/master/BlazorServerApp/Testing/screenshot-one.png)

### Screenshot 2 - Product page view

![Screenshot 2](https://github.com/ArbaazPatwari/CO550-Blazor-Shopping/blob/master/BlazorServerApp/Testing/screenshot-two.png)

### Screenshot 3 - Shopping cart view

![Screenshot 3](https://github.com/ArbaazPatwari/CO550-Blazor-Shopping/blob/master/BlazorServerApp/Testing/screenshot-three.png)

## Screenshot 4 - Updated shopping cart view

![Screenshot 4](https://github.com/ArbaazPatwari/CO550-Blazor-Shopping/blob/master/BlazorServerApp/Testing/screenshot-four.png)