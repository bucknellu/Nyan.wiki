Another good definition for Nyan is the recursive acronym: "Not Yet Another N-mapper", and this can be explained by the `MicroEntity<T>` class, which is also a recursive class. 

So, you might ask: **What the hell** the entity class is recursive?

We can start explaining that `MicroEntity` is not only an entity class: `MicroEntity` can be the repository, the database initializer and the endpoint for all the operations concerning the entity. 

In fact you even don't need to instantiate it. Its default constructor is static, so when the class is called, everything about it is initialized, instantiated and checked. 

# Basic Use

We can start with an example of our samples, where we define the following entity class:

    namespace Nyan.Samples.Console.Model
    {
        [MicroEntitySetup(TableName = "Users")]
        public class User : MicroEntity<User>
        {
            [Key]
            public int id { get; set; }
            public string Name { get; set; }
            public string Surname { get; set; }
            public bool isAdmin { get; set; }
            public DateTime? BirthDate { get; set; }
        }
    }

With this statement, we defined the entity object, its corresponding object in the database, some native operations such select all records, select one record by id, select a record using a lambda predicate (or lambda expression, whatever), insert a record, update a record, delete a record, database integrity check, etc., etc., etc.

# WAT

Yes, that's what you read. All these operations are implemented by default. 

# Okay, how I select all records?

One line should be good enough:

    var allUsers = User.Get();

As we mentioned before, you will not need to instantiate anything. Just use it. Nyan will make the rest of the heavy job for you. 

# Fair enough, but how can I select a record by a criteria?

Well, if you like lambda predicates like us (following Linq, Entity Framework and so on), you'll like the way Nyan selects records based on a condition.

In our console sample, we have something like this:

    aListOfUsers = User.Where(x => x.id > 3000).ToList();