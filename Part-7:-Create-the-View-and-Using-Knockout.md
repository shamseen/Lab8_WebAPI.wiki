**1. What attribute makes a one way data binding?**

In the View, the `data-bind` attribute for any element binds the element to a specified ViewModel property. In the ViewModel, `ko.observable()` or `ko.observableArray()` is assigned to a certain property to make it bind-able.

**2. What attribute creates a list of elements?**
`<ul></ul>` or `<ol></ol>` makes the block for the list (bulleted and numbered, respectively) and `<li></li>` makes each list item.

**3. What URL does the JavaScript use to load the data from the server? What method is called in your server code?**

[/api/books/](/api/books/). The GET method is called.