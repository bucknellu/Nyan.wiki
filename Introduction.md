Welcome to the first page of Nyan Wiki! 

You should be asking: why another .NET ORM framework? What about Entity Framework? Or Dapper?

Well, the main goal here is to explore a part of .NET framework that these two usually don't use too much: static contexts. But not only this.

Suppose you want to implement second-level caches in your system. It is known that Controller lifecycles in MVC dispose the context after the execution, eliminating cache in the next stages. So we asked ourselves: is this the behavior we expect?

Going further: suppose you're interested to test a new database technology. Simply switching the provider should be easy in theory, but depending of your choices, you'll need to Google across errors and all types of unexpected situations. And I'm still in Entity Framework issues. 

# Let's talk about a Static Context

Dynamic contexts are cool, but one point that deserves attention is: are the new applications **really** fast? Or our hardware *zeitgeist* is able to hide this from us?

Stack Overflow's implementation makes extensive use of static contexts. It's all about performance. We received this message and our attempt is to bring this performance effort into an accessible fashion.

# Let's talk about Packages

One of the main Nyan prerogatives is: if some component can be coupled into Nyan, Nyan should know how to identify it. 

At Nyan initialization, Nyan checks all the references. Each reference recognized as a Package is bootstrapped afterwards. 

This makes possible add and use zero-configuration packages, and the fast substitution of a package by another that implements the same aspect. 

By standards, a Nyan package should have a bundle class that implements `IPackage`. 