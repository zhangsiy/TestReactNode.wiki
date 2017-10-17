### DDD (Domain Driven Design)
#### Layers
* Presentation
* Application
  * Application Services
  * View Models
* Domain 
  * Domain Models
    * Object Oriented 
    * Domain Model Entities
      * Only factories, private setters, no public constructors, value types, aggregates
      * Anemic model is sometimes seen here. Considered an anti-pattern
  * Domain Services
    * Mainly handles persistence
    * Cross aggregates needs
    * Invoke infrastructure services, such as sending emails
    * Comes from business requirements
    * Approved by domain experts
* Infrastructure
  * Persistence (Data Store)
  * Security
  * Logging & Tracing
  * IoC (Inversion of Control)
  * Caching
  * Network
* Value Types
  * Fully defined by its properties
  * Immutable 
  * No need for uniqueness 
* Entities 
  * Need uniqueness
  * Need ID attribute to ensure uniqueness
  * Has both data and behavior/methods
  * No persistence
* Aggregates
  * Collection of Value Types and Entities
  * Cluster of objects that are treated as one in the eyes of updates
  * Changes on any part of an aggregate should be guarded with transactional integrity
  * Take care persistence of fellow encapsulated objects
  * Cascade updates and deletions throughout the graph
  * Access to encapsulated objects always through navigation
  * Repository and Aggregate is 1-1 
* Aggregate Roots
  * The only one representative of an aggregate, where the world interact with.
  * World cannot directly interact with any objects of an aggregate other than the root
* CQRS
  * Separate the concerns of Commands and Queries
    * Often ends up with write line of code in one assembly, and read line of code in another.
  * Command
    * Stack still can use the 4-layer architecture, but is only from top down
    * Though the Domain layer implementation is completely different from traditional
  * Query
    * Stack will not have Application and Domain layers, instead, just focus on data access and DTOs
  * Benefits
    * Scalability. Since read and write concerns are now separated, optimization can be done with more freedom and focus
* Event Sourcing
** Bus
** Saga
** Event Replay
*** This is not to replay the commands, this is just to look into the event data logged, and try to read/project them out to produce the final/current state of the aggregate
* Types of subscription to event
** Volatile 
** Catch-up
** Persistent

#### Case Study
* https://www.mirkosertic.de/blog/2013/04/domain-driven-design-example/