**1. What class handles seeding the database?**

`internal sealed class Configuration : DbMigrationsConfiguration<Lab8_WebAPI.Models.Lab8_WebAPIContext>`

**2. What method do you use to add initial data?**

`protected override void Seed(Lab8_WebAPI.Models.Lab8_WebAPIContext context)` and within that, the `context.Authors.AddOrUpdate` for Authors, and `context.Books.AddOrUpdate` for Books.

**3. How do you make sure you don’t add the data twice?**

For each new initialization, set the ID to a literal integer. So the first book has `ID = 1`, the second has `ID = 2`, and so on.