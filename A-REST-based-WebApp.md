If you are a Web Developer things should start to get really interesting. First, let's create a completely blank web solution:

##Setup

- **Create a project**  
  Since we want something quick and dirty, let's create a Console app:  
`File > New > Project > ASP.NET Web Application`  
   Let's name it *NyanRESTWebAppSample*. It can be a completely blank App - Select the Empty template, no Authentication, uncheck any folder and core references that may be checked by default (Web Forms, MVC, Web API.) No Azure hosting as well. No place like `127.0.0.1`.

- **Install Nyan dependencies**  
  We are going to reuse several packages from the console sample:  

```console
Install-Package Nyan.Core
Install-Package Nyan.Modules.Data.SQLCompact
Install-Package Nyan.Modules.Log.ZeroMQ
Install-Package Nyan.Modules.Cache.Memory
Install-Package Faker.Net.Portable
```

We will also need the module responsible for hooking our model to REST endpoints (through WebApi):  

```console
Install-Package Nyan.Modules.Web.REST
```

- **Prepare bootstrapping/shutdown sequences**  

Now we need to hook up the REST module to the initialization procedure, so it can properly register endpoints. In this sample, we will use a `Global.asax` class:

```csharp
using System;
using System.Web;

namespace NyanRESTWebAppSample
{
    public class Global : HttpApplication
    {
        protected void Application_Start(object sender, EventArgs e)
        {
            Nyan.Modules.Web.REST.Sequences.Start();
        }

        public void Application_End()
        {
            Nyan.Modules.Web.REST.Sequences.End();
        }
    }
}
```

##Data Model

Let's re-purpose (read: copy/paste) the User class from the console sample:  

```csharp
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
```

And now, the sleight of hand: Let's add a API Controller to the mix:

```csharp
[RoutePrefix("data/users")]
public class UserController : MicroEntityWebApiController<User>
{
}
```

`MicroEntityWebApiController<>` is the class responsible for exposing a MicroEntity class (in this case, `User`) to the world via REST interface.

`[RoutePrefix("data/users")]` behaves the same way as regular WebApi controllers - it maps a partial URL to methods from the class being managed.

This is enough to have your class exposed via a REST endpoint. Now, run the project:

...and see a catastrophic error page pop on your face!

```
HTTP Error 403.14 - Forbidden
The Web server is configured to not list the contents of this directory.
```

That's to be expected; we didn't even create a index.html page. But, if we look at the logger window, we'll see this:

```console
    |\_/|
   >(o.O)<           Nyan 0.0.1.38511
   c(___)
Settings          : Nyan.Core.Settings.DefaultSettingsPackage
Cache             : Nyan.Modules.Cache.Memory.MemoryCacheProvider
Environment       : Nyan.Core.Modules.Scope.DefaultScopeProvider
Log               : Nyan.Modules.Log.ZeroMQ.ZeroMqLogProvider
Encryption        : Nyan.Core.Modules.Encryption.NullEncryptionProvider
Authorization     : Nyan.Core.Modules.Identity.NullAuthorizationProvider
Global BundleType : Nyan.Modules.Data.SQLCompact.SqlCompactBundle
App Location      : c:\users\localuser\documents\visual studio 2015\Projects\NyanRESTWebAppSample\NyanRESTWebAppSample\bin
App Data          : c:\users\localuser\documents\visual studio 2015\Projects\NyanRESTWebAppSample\NyanRESTWebAppSample\App_Data
Stack status      : Operational
WebApi REST       : Routes registered.
              GET : stack/search/{term}
     GET POST PUT : data/users/
              GET : data/users/new
       GET DELETE : data/users/{id}
              GET : data/users/{id}/{entityReference:alpha}
```

See that little part at the end, `WebApi REST`? It indicates that the REST endpoints are actually available (and which HTTP verbs are supported.) By default, it was launched under IIS Express, so you may have a URL that looks like this: 

`http://localhost:65235/`

That's your WebApp's base URL. Now, try this:

`http://localhost:65235/data/users/`

And you'll get this awesome response!

`[]`

That's a JSON reply - an empty collection - indicating that your table is empty. We can obtain a representation of a brand new object, though - type this:

`http://localhost:65235/data/users/new`

And you'll receive:

`{"id":0,"Name":null,"Surname":null,"isAdmin":false,"BirthDate":"2015-12-02T00:28:40.5013283-05:00"}`

Now we're talking. That's a special endpoint that provides an object that was just created via `New`, serialized, and sent to the WebApi pipeline.

...This doesn't do much, right? So let's create some custom methods:

```csharp
[RoutePrefix("data/users")]
public class UserController : MicroEntityWebApiController<User>
{
    [Route("wipe")]
    [HttpGet]
    public void Wipe()
    {
        Current.Log.Add("Wiping all User data", Message.EContentType.Maintenance);
        Model.User.RemoveAll();
    }

    [Route("make/{count}")]
    [HttpGet]
    public void Make(long count)
    {
        Current.Log.Add("Creating " + count + " new records", Message.EContentType.Maintenance);

        for (int i = 0; i < count; i++)
        {
            try
            {
                new User
                {
                    Name = Faker.Name.First(),
                    Surname = Faker.Name.Last(),
                    isAdmin = (Faker.RandomNumber.Next(0, 2) == 0),
                    BirthDate = DateTime.Now
                }.Save();

            }
            catch (Exception e)
            {
                Current.Log.Add("Something went wrong while creating a new fake user: " + e.Message, Message.EContentType.Warning);
            }
        }
    }
}
```

We now have two brand new toys:

- the `make` action, that accepts one parameter N, and creates N fake records; and
- the `wipe` action, that clear the table.

Give `make` a try, and create 5 fake records:

`http://localhost:65235/data/users/make/5`

There will be no return from this method, so now pay avisit again to the main controller route:

`http://localhost:65235/data/users/`

And now you see the 5 random records in all their JSON glory!

```json
[{"id":1,"Name":"Sallie","Surname":"Heathcote","isAdmin":true,"BirthDate":"2015-12-02T00:37:20.75"},
{"id":2,"Name":"Mathilde","Surname":"Tremblay","isAdmin":false,"BirthDate":"2015-12-02T00:37:20.837"},
{"id":3,"Name":"Napoleon","Surname":"Legros","isAdmin":false,"BirthDate":"2015-12-02T00:37:20.877"},
{"id":4,"Name":"Penelope","Surname":"Wilkinson","isAdmin":false,"BirthDate":"2015-12-02T00:37:20.92"},
{"id":5,"Name":"Wilfrid","Surname":"Runolfsdottir","isAdmin":true,"BirthDate":"2015-12-02T00:37:20.96"}]
```

Let's try to fetch a specific record - say, 3:

```
http://localhost:65235/data/users/3
```

The result:

```
{"id":3,"Name":"Napoleon","Surname":"Legros","isAdmin":false,"BirthDate":"2015-12-02T00:37:20.877"}`
```

Now hit the wipe endpoint, and try the main controller route again:

`http://localhost:65235/data/users/wipe`, followed by  
`http://localhost:65235/data/users/`

And the records will be gone again.

The main endpoint supports all standard REST methods via HTTP requests - `POST` and  `PUT` (which behaves similarly), `DELETE` and `GET`. They're equivalent to the Save(), Delete() and Get() MicroEntity methods.