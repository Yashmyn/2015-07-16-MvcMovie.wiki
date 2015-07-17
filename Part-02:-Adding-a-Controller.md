<b>Q1:</b> Explain the Default route in an MVC application (controller, action, id). Give an example controller name, action name, and a parameter.

<b>A:</b> It's in the RouteConfig.cs in the App_Start file. _____
HelloWorld/Welcome/numtimes

<b>Q2:</b> What are the default Controller and Action?

<b>A:</b> The "Home" controller and the "Index" action method.

<b>Q3:</b> What are two different ways to reach action methods with two or more parameters: Describe how you would use each.

<b>A:</b> One way: We can pass parameter information from URL to the controller. (But passing the information from the URL could overload your code.) Alternatively we can route information directly through the RegisterRoutes method. 