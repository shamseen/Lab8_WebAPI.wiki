**1. What ko function manages the details binding?**

`getBookDetail` in the View Model, `data-bind="click: $parent.getBookDetail"` in the View.

**2. How does the code know whether or not to display details?**

`<!-- ko if:detail() --> <!-- /ko -->`  checks to see if the request for the details of the specific book returned null. If it is, it'll display a Not Found error.

**3. When does the application load the book details? What action triggers the loading?**

When the Details anchor is clicked. Before that, no details are shown because they are defaulted to `null`. 
The click calls the `getBookDetail` function, which sends an AJAX request to the server. Once that's returned, it'll automatically update the `self.details()` property in the ViewModel. KO then detects the change in the View Model to not `null`, so the table is shown.