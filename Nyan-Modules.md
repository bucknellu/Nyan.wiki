Nyan comes with quite a few adapters out of the box for your stack needs. There's no secret to use them: just make a reference in your project if you're using the sources, or install the desired NuGet packages.

# Cache

One of the main goals of Nyan is to be one of the fastest .NET available frameworks. One concern of the creators is about why so modern frameworks demand so much hardware capabilities, at the cost of many seconds to render a page or perform a not-so-complicated action. 

We have in mind that the majority of the world applications (specially the ones made mostly by juniors) don't make use of any cache (except if some framework has a native cache, but this is another story), so we implemented two cache types for you:

* **Memory**, which makes use of the standard good and old machine RAM;
* **Redis**, which uses [Redis](http://redis.io/), a data structure store.

# Data

Nowadays, the data component should be a discomplicated part of a system, but unfortunately this is not what we observe in applications everyday. Lots of applications around the world are still dependent of user schemas, and the available .NET ORM's err by two reasons:

 1. A rich ORM in functions and features is poor in performance;
 2. A rich ORM in performance is poor in functions and features.

Our challenge is to overcome these two reasons, and a third one:

 - ORM's have support with almost any database technology, but this can demand configuration, and this configuration is not simple that it can seem.

We don't want that our users lose lots of time and patience struggling with database configurations, so we packaged all these technologies in ready-to-use Nyan packages (see each link below for more information about the standard configuration of the corresponding package):

* MySQL
* Oracle
* PostgreSQL
* SQL Server Compact
* SQLite
* Microsoft SQL Server

# Encryption

Suppose that you are developing a web system and would like to implement some level of encryption but you don't know where to start. 

Well, we worry about you. Nyan has native encryption modules. At this moment, just one, but it's a good start:

* AES/Rijndael

# Identity Providers

* ASP.NET Identity

# Log

There are many ways to implement logs in your application. The most modern approaches use techniques like dependency injection to resolve a log provider instance at runtime. 

Nyan takes another direction. As the Settings Container finds all dependencies that are registered in assembly references, at least one basic log engine is registered at application startup. But we like to take one more step further: it is desirable that our logging package can support multicast. We implemented the following packages that support it:

* ZeroMQ

# Web

Nyan had its very development powering a Web API application. It's only fair that we provide some Web API package for you:

* WebApi REST