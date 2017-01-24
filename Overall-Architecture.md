This project, as much as possible, will follow the [Clean Architecture](https://app.pluralsight.com/library/courses/clean-architecture-patterns-practices-principles/table-of-contents) patterns, practices and principals.

This means we will have a project structure that includes:  
**Api** - This acts as the service layer for the application. We are using [NancyFX](http://nancyfx.org/) for our service layer framework  
**Application** - This project is referenced by the **Api** and defines the Commands and Queries that make up our application's use cases  
**Common** - This project is referenced by all other projects in the solution and defines Interfaces and Helpers that are useful across all projects  
**Domain** - This project is referenced by the **Application** and contains our Entities, ValueObjects and Aggregate Roots  
**Infrastructure** - This project is referenced by the **Application** and contains any 3rd party services that we need  
**Persistance** - This project is referenced by the **Application** and contains all of our database access code