# Welcome to the AI4E wiki
This is the documentation of the 'Application Infrastructure for the Enterprise' (AI4E) library.
The library extends Asp.Net Core with functionality needed in medium to larger sized enterprise applications.

## Messaging
A major project goal is to decouple applications services, that are needed to support the domain, from architectural and infrastructural code, like controllers, views, databases, etc. Therefore a flexible pattern has evolved, named "messaging pattern" in the project. All interactions of several actors (like method calls) are replaced by invocing the messaging system with one of several types of messages. Although there is no special meaning of the different message types to the system, it established to be good practice to use one of the three types.
* **Commands**<br>Indicates that an action of a specified type shall be invoced. Normally there is no result.
* **Queries**<br>Queries a set of data matching the query criteria.
* **Events**<br>Notifies that an event happend in the system. Normally there is no result.

## Storage
Traditionally, enterprise applications used large SQL-databases with ORMs like EntityFramework(Core) or NHibernate to support object-relational mapping. With the advent of No-SQL databases, like document-stores, key-value-stores, etc. and technices, that allow us to focus more on our model than building a data-centric application, like event-sourcing, we can go another route. The project introduces two storage mechanisms that are used in combination to support a rich features application model.

### Entity store
The entity store is used to store and load whole aggregates of entities. It therefore supports four different operations.
* Store an aggregate
* Delete an aggregate (This is currently unimplemented)
* Get all aggregates of a specified type
* Get a single aggregate by its type and id

With the exception of retrieving an aggregate by its type and id, the entity store does not support querying at all. Therefore it is possible to use liteweight (No-SQL-) databases as backing store.

### Data store
In conjunction to the entity store, the data store is general purpose. It supports storing and querying data of any type with any query supported by the underlying store. Transactions are currently not supported and its debatable if they are ever implemented.

## Modularity
[TODO]