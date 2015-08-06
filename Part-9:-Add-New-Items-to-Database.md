**1. How does KO create a new book object to bind to the form elements?**

The ViewModel creates an object called `newBook` and all its properties are `observable`s. The properties themselves are tied to the input elements in the View's form.

**2. How does that object get sent to the server?**

The submit button in the form is connected to the `addBooks()` function. This function copies the `newBook` object's properties into a new variable called `book`. Then it tells `ajaxHelper` to `POST` `book` to the Authors db (using the specific URI [/api/authors/](/api/authors/)).

**3. What HTTP Verb is used to communicate with the server?**

POST