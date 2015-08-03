**1. What are the names of your controller methods?**

For the BooksController: GetBooks, GetBook, PutBook, PostBook, DeleteBook, Dispose, and BookExists. Similarly for AuthorsController.

**2. How many tables will your database contain?**

Two: Books and Authors

**3. What model types did you create, and what do they store?**

Author stores properties for an `Author class`, Book stores properties for a `Book class`, and Lab8_WebAPIContext stores the `DbContext` for the other models' `DbSet`s. That last one allows me to seed both tables in a single migration.