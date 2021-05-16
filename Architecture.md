# High level overview

The backend service is split into several modules that focuses on a specific purpose.

1. Domain - This serves as the "business" use case definitions. All requirements are defined here, such as api endpoints and contracts between modules. This module changes infrequently.
2. Persist - Communication with a database. The database can be anything, as long as it follows the contract the domain defines.
3. Mt-Api - Exposes api endpoints.
4. Validator - Validates incoming payloads from an exposed endpoint before sending it off to persist.
5. Libs - Generic libraries that can be used.

# Hexagonal Architecture (aka Ports and Adapters)

![image](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fjmgarridopaz.github.io%2Fassets%2Fimages%2Fhexagonalarchitecture%2Ffigure1.png&f=1&nofb=1)

Money Tree's architecture is based off of Hexagonal Architecture (see above image). The center, shaped like a hexagon, is where the business logic is defined. Money Tree's business logic is defined here (domain module).

Let's focus on the right side of the picture, the **driven actors**. In terms of hexagonal architecture, each actor is its own module. Money has several of these actors, like persist, mt-api, and validator. Usually, these modules are decoupled from each other but sometimes they may have some dependency. It's important to note that the domain logic has **no dependency** whatsoever. This is because business logic hardly ever changes and if does, a large refactor tends to occur. 

One major advantage of this architecture is the ease of hot-swapping technologies. For example, Money-Tree currently uses Postgres as the database. I could easily switch it out for Mongo or neo4j without much refactoring outside of the persist module. This is because it still needs to follow the contracts defined by the domain logic.

# Inversion of control (IoC)

The way the modules are defined and interacted demonstrates [inversion of control](https://en.wikipedia.org/wiki/Inversion_of_control). This promotes modularity, promotes testability, and to me, readability. The modules are clear at what they're suppose to do. It is also clear on how it's connected to the system. 

# Dependency Injection (DI)

Implementing IoC is easy and it is achievable through dependency injection. Most popular frameworks already support DI in some way - Spring, Micronaut, etc. You can also use a DI library like Guice as well.

Dependency injection is a neat concept that "decouples" modules. Rather than having a module construct another object to gain access to functions it needs, it will receive those dependent functions in the constructor. This is advantageous because it helps a lot with testing. A more nuanced advantage is that it removes boilerplates and helps modules "black-boxed" from how dependent functions are implemented. All it knows that is has the capability to call such functions and should expect it to do what it is supposed to do.

## Money Tree's DI

Money Tree doesn't use any frameworks or any third party libraries for DI (like Guice). Rather, it uses interface-based dependency injections. I designed it this way for a couple reasons:
* Spring's liberal use of annotation is already on the level of black magic. Unless you are someone who reeaaalllyyy understands the behind the scenes, I think it shields a lot of cool stuff happening from people. I have nothing against Spring...it is a very powerful tool, well established in the enterprise space, and easy to use. Spring is the way to go if you want to spin up an endpoint.
* Interface-based dependency injection provides a clearer picture of your code. You have to manually initialize all sorts of modules and glue them together which I believe gives a greater control of the modules. The downside of this is that initialization can be [very long](https://github.com/fruitbraker/money-tree/blob/master/mt-api/src/main/kotlin/moneytree/MtApiMain.kt). Money Tree doesn't have much going on, but imagine a system with a lot modules. However, I believe this trade off is worth it.

Money Tree has an [older iteration](https://github.com/fruitbraker/money-tree-old) that uses Guice. I retired that repository because I ran into troubles getting Guice to work. I solved the issue by [manually building](https://github.com/fruitbraker/money-tree/commit/9c3bbe4e658a0bf1bbf438e8adf5d6444235fe9b) a newer version and integrating it to the project. I found that process to be tedious and dumb, so I decided to ditch the library because I found it was easier.