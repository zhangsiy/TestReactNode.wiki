## Concepts
###  .Net Core Vs. Mono
* .Net Core
  * .NET Core 5 is a modular runtime and library implementation that includes a subset of the .NET Framework.
    * No UI Libraries, which are tight coupled with Windows
  * Supported on Windows, Mac and Linux.
  * Consists of a set of libraries, called “CoreFX”, and a small, optimized runtime, called “CoreCLR”.
  * Modular. Pull in, on demand, the needed subset of libraries to use.
  * Deployment leap: Enables bundling of .NET itself into your application deliverable, with no need for .NET to be present on the target machine(s)
  * .NET Core is open-source
  * ![](http://steveperkins.com/wp-content/uploads/2015/05/2577.DotNet2015.png-550x0.png)
* Mono
  * Open source alternative to .Net
  * Not Microsoft project
  * Using C# to write Mobil Apps 

### .Net ExecutionContext Vs. SynchronizationContext
* https://blogs.msdn.microsoft.com/pfxteam/2012/06/15/executioncontext-vs-synchronizationcontext/

### SqlServer Clustered Vs. Non-clustered Index
Quoted from MSDN
> 
An index is an on-disk structure associated with a table or view that speeds retrieval of rows from the table or view. An index contains keys built from one or more columns in the table or view. These keys are stored in a structure (B-tree) that enables SQL Server to find the row or rows associated with the key values quickly and efficiently
>
* Clustered
  * Clustered indexes sort and store the data rows in the table or view based on their key values. These are the columns included in the index definition. There can be only one clustered index per table, because the data rows themselves can be sorted in only one order.
  * The only time the data rows in a table are stored in sorted order is when the table contains a clustered index. When a table has a clustered index, the table is called a clustered table. If a table has no clustered index, its data rows are stored in an unordered structure called a heap.
* Nonclustered
  * Nonclustered indexes have a structure separate from the data rows. A nonclustered index contains the nonclustered index key values and each key value entry has a pointer to the data row that contains the key value.
  * The pointer from an index row in a nonclustered index to a data row is called a row locator. The structure of the row locator depends on whether the data pages are stored in a heap or a clustered table. For a heap, a row locator is a pointer to the row. For a clustered table, the row locator is the clustered index key.
  * You can add nonkey columns to the leaf level of the nonclustered index to by-pass existing index key limits, 900 bytes and 16 key columns, and execute fully covered, indexed, queries. For more information, see Create Indexes with Included Columns.
>
Both clustered and nonclustered indexes can be unique. This means no two rows can have the same value for the index key. Otherwise, the index is not unique and multiple rows can share the same key value. For more information, see Create Unique Indexes.
Indexes are automatically maintained for a table or view whenever the table data is modified.

### AWS Vs OpenStack
* AWS
  * Public Cloud
  * All hardware/capacity are provided by Amazon
  * SLA 99.95%
  * Better for geographical distributed customer base: AWS has more data centers
  * To carve out dedicated computational power for a group of users: VPC
* OpenStack
  * Private Cloud
  * Framework on top of private date center
  * SLA depends on IT team
  * Better for performance needs: full control over computing capacity allocation
  * Better support for segregation: Can easily specify the resource allocation on project/user-group basis.
 
### AWS
#### VPC
* Amazon Virtual Private Cloud (VPC) is a commercial cloud computing service that provides users a virtual private cloud, by "provision[ing] a logically isolated section of Amazon Web Services (AWS) Cloud".

#### IoT
* AWS IoT is a managed cloud platform that lets connected devices easily and securely interact with cloud applications and other devices. AWS IoT can support billions of devices and trillions of messages, and can process and route those messages to AWS endpoints and to other devices reliably and securely. 

### Terms
#### IoT - Internet of Things
* The internet of things (IoT) is the network of physical objects—devices, vehicles, buildings and other items—embedded with electronics, software, sensors, and network connectivity that enables these objects to collect and exchange data.

### Security
#### XSS
* Cross-site scripting
  * The target site allows direct display/replay of user-entered contents on its pages
  * So that users can type in HTML content (e.g. in a search box or a comment box), with script tags, and when the page load, the script will get ran. 
  * So now when a victim land on the page or execute a link containing the script tags, the program get ran could steal the authentication information (cookie or from request header, the authorization bearer), and send that to the attacker.

#### JWT
* Json Web Token
* https://jwt.io/introduction/ 
* <img src="https://cdn.auth0.com/content/jwt/jwt-diagram.png" width="600">
* Auth0 is based on JWT 

#### OAuth 2.0
* OAuth 2.0 is an open protocol to allow secure authorization in simple and standard method from web, mobile and desktop applications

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

### Random Topics
#### Composition Root
* Quotes from [Mark Seemann's Blog](http://blog.ploeh.dk/2011/07/28/CompositionRoot/)
* The only place where the entire dependency injection graph is built
* As close as possible to the application's entry point.
* A Composition Root is a (preferably) unique location in an application where modules are composed together.
* **Only applications should have Composition Roots. Libraries and frameworks shouldn't.**
* A DI Container should only be referenced from the Composition Root. All other modules should have no reference to the container.
* Example places to have the composition root
  * In console applications it's the Main method
  * In ASP.NET MVC applications it's global.asax and a custom IControllerFactory
  * In WPF applications it's the Application.OnStartup method
  * In WCF it's a custom ServiceHostFactory

#### Reverse Proxy
* In computer networks, a reverse proxy is a type of proxy server that retrieves resources on behalf of a client from one or more servers. These resources are then returned to the client as though they originated from the proxy server itself.
* While a forward proxy acts as an intermediary for its associated clients to contact any server, a reverse proxy acts as an intermediary for its associated servers to be contacted by any client.
* Quite often, popular web servers have also some reverse-proxying functionality, acting as shields for application frameworks with weaker HTTP capabilities

### Common Terms
#### ACID
* In computer science, ACID (Atomicity, Consistency, Isolation, Durability) is a set of properties of database transactions.

#### SOLID
* In computer programming, SOLID (single responsibility, open-closed, Liskov substitution, interface segregation and dependency inversion) is a mnemonic acronym introduced by Michael Feathers for the "first five principles" named by Robert C. Martin in the early 2000s that stands for five basic principles of object-oriented programming and design.
  * S = Single responsibility principle
    * a class should have only a single responsibility (i.e. only one potential change in the software's specification should be able to affect the specification of the class)
  * O = Open/closed principle
    * “software entities … should be open for extension, but closed for modification.”
  * L = Liskov substitution principle
    * “objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program.” See also design by contract.
  * I = Interface segregation principle
    * “many client-specific interfaces are better than one general-purpose interface.”
  * D = Dependency inversion principle
    * one should “Depend upon Abstractions. Do not depend upon concretions.”