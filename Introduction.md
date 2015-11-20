Welcome to the first page of Nyan Wiki! 

You should be asking: why another .NET ORM framework? What about Entity Framework? Or Dapper?

Well, the main goal here is to explore a part of .NET framework that these two usually don't use too much: static contexts. But not only this.

Suppose you want to implement second-level caches in your system. It is known that Controller lifecycles in MVC dispose the context after the execution, eliminating cache in the next stages. So we asked ourselves: is this the behavior we expect? or the behavior we want?

Going further: suppose you want to test a new database technology. Simply switching the provider should be easy in theory, but depending of your choices you'll need to Google across errors and all types of unexpected situations. And that's just about Entity Framework issues. 

# Motivation

[The introduction of ZeroMQ](http://zguide.zeromq.org/page:all#Fixing-the-World) is a good place to start:

> There have been many attempts to solve the challenge of connected code. There are thousands of IETF specifications, each solving part of the puzzle. For application developers, HTTP is perhaps the one solution to have been simple enough to work, but it arguably makes the problem worse by encouraging developers and architects to think in terms of big servers and thin, stupid clients.

> So today people are still connecting applications using raw UDP and TCP, proprietary protocols, HTTP, and Websockets. It remains painful, slow, hard to scale, and essentially centralized. Distributed P2P architectures are mostly for play, not work. How many applications use Skype or Bittorrent to exchange data?

> Which brings us back to the science of programming. To fix the world, we needed to do two things. One, to solve the general problem of "how to connect any code to any code, anywhere". Two, to wrap that up in the simplest possible building blocks that people could understand and use easily.

> It sounds ridiculously simple. And maybe it is. That's kind of the whole point.

First of all, yes, we **really** want to try to fix the world at some way. 

Second, we want to be these "building blocks". We want that Nyan become a framework that "people could understand and use easily". 

Third, we use ZeroMQ (see Messaging). 

# Let's talk about Static Context

Dynamic contexts are cool, but one point that deserves attention is: are the new applications **really** fast? Or our hardware *zeitgeist* is able to hide this from us?

Stack Overflow's implementation makes extensive use of static contexts. It's all about performance. We received this message and our attempt is to bring this performance effort into an accessible fashion.

# Let's talk about Packages

One of the main Nyan prerogatives is: if some component can be coupled into Nyan, Nyan should know how to identify it. 

At Nyan initialization, Nyan checks all the references and assemblies present. Each reference recognized as a Provider (or a Package that allows for further provider customization) is internally bootstrapped afterwards. 

That makes possible to add and use zero-configuration setups, and the fast substitution of a package by another that implements the same aspect. 

By standard, a Nyan module should have at least one class that implements an available Provider. The Provider categories are Database, Log, Cache, Encryption, Authorization and Environment.