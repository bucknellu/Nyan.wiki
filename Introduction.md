Welcome to the first page of Nyan Wiki! 

You should be asking: why another .NET ORM framework? What about Entity Framework? Or Dapper?

Well, the main goal here is to explore a part of .NET framework that these two usually don't use too much: static contexts. But not only this.

Suppose you want to implement second-level caches in your system. It is known that Controller lifecycles in MVC dispose the context after the execution, eliminating cache in the next stages. So we asked ourselves: is this the behavior we expect? or the behavior we want?

Going further: suppose you want to test a new database technology. Simply switching the provider should be easy in theory, but depending of your choices you'll need to Google across errors and all types of unexpected situations. And that's just about Entity Framework issues. 

# Let's talk about Static Context

Dynamic contexts are cool, but one point that deserves attention is: are the new applications **really** fast? Or our hardware *zeitgeist* is able to hide this from us?

Stack Overflow's implementation makes extensive use of static contexts. It's all about performance. We received this message and our attempt is to bring this performance effort into an accessible fashion.

# Let's talk about Packages

One of the main Nyan prerogatives is: if some component can be coupled into Nyan, Nyan should know how to identify it. 

At Nyan initialization, Nyan checks all the references and assemblies present. Each reference recognized as a Provider (or a Package that allows for further provider customization) is internally bootstrapped afterwards. 

That makes possible to add and use zero-configuration setups, and the fast substitution of a package by another that implements the same aspect. 

By standard, a Nyan module should have at least one class that implements an available Provider. The Provider categories are Database, Log, Cache, Encryption, Authorization and Environment.