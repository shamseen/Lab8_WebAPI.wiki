**1. Describe how you display SQL queries in the debug console.**

In the constructor for the web api context, you call the database log and set it (via lambda expression) to the debug console that has the query passed in as a string. You call the System.Diagnostics.Debug.WriteLine method and pass in the query as a string. `this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);`

**2. What method controls if related entities are loaded?**

In the GetBooks() method, the `Include` method for the Books table is needed to also grab the associated Authors for each book (via lambda expression).

     public IQueryable<Book> GetBooks()
        {
            return db.Books.Include(b => b.Author);
        }

**3. What Columns are used to create relationships between tables?**

In the Books table, the `AuthorID` column. In the Authors table, the `ID` column.

**4. How does Entity Framework map key relationships? What are the Model object properties?**

EF recognizes when two models should be linked when the model that is referring (Book) has a _foreign key_ named with the other model's name (Author) and _its key_ (Author's). Since Author has a key of ID, Book has a foreign key of `AuthorID`, the `AuthorID` in the Book record will map to the `ID` of the Author record-- once the tables are linked.

**5. What problems are caused by Circular References?**

Prevents static linking, because Book depends on Author, which depends on Book. Also, both class have to be recompiled every time either one of them is changed. All around, not a good time.