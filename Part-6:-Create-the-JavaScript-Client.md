**1. What does the Install-Package do?**

It's pretty much the same as going to the NuGet Package Manager, finding the package you want to install, and clicking Install -- but through the Package Manager Console. Makes NuGet find the package that was named from the package source and will install any additional packages that the first one may depend on. It copies the files and adds the references in the solution. This can be seen in the Refrences folder in the Solution Explorer.

**2. What is Knockout.js?**

A library of code for JavaScript. It allows for a simple two-way data binding mechanism between HTML elements and the model data that they're exposing. Instead of you having to write extra code to track change requests and change the underlying data and HTML yourself, KO automatically tracks dependencies between the HTML and underlying data. If the model data changes, the HTML will automatically change, and vice versa (two-way data binding). Example: when someone deletes an item from their shopping cart, you have to delete that model data, change the HTML element, and update the price on your own. KO will change that stuff more easily.

**3. What is a view model?**

It's like a specialized controller. It holds the abstract features of the view, but no markup. So it will hold a list of books, but no presentation. Also, it's not persistent data, just the unsaved data the user is working with. Knockout automatically tracks dependencies between view model and view.