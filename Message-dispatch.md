[TODO: Intro]

## Messages and message data

### Message patterns 
The AI4E messaging infrastructure does not know anything about message types. Messages can be of any arbitrary type, they should be serializable when using the remote messaging system used for communication between modules.
Some extended functionality needs the messages to fulfill certain constraints. These constraints are described at the respective places.
Although it is not obligatory to use specific types of messages, it turns out to be good practice to use the following types of messages.

* Commands
* Queries
* Events
* View extensions
* Http-dispatch-messages

### Commands
Commands indicate that a specific action shall be perfomed by the message handler. The action is specified by the message type, while the message itself can specify argument for the action. In general providing a result is possible while disregarded. Commands are send [point-to-point](https://github.com/AI4E/AI4E/wiki/Messaging#point-to-point) normally.

#### Declaring a command
To declare a command message, create a public class with a name that describes the action that shall be performed. It is good practice to suffix the type with 'Command' to clearly identify the type as command. The class shall be immutable to prevent a concurency conflict and should only contain the information needed to perform the specific action. A command is not responsible for validating the data that it contains. This is the job of the command handler.
For example, to perform an action to rename a user (ignoring concurrency conflicts), a possible command implementation can look like the following. 
````
// Commands should be sealed to ensure immutability
// Commands should describe the to be performed action and be suffixed with 'Command'
public sealed class UserRenameCommand 
{
    // Command should be serializable, so the constructor parameters names 
    // must match the property names (ignoring case)
    public UserRenameCommand(int userId, string userName)
    {
        // Do not shield for possibly invalid values here.
        UserId = userId;
        UserName = userName;
    }

    // Commands should be immutable
    public int UserId { get; } 
    public string UserName { get; }
}
````
#### The stateful messaging system
Note that the implementation above does not follow the constraints, as defined be the stateful messaging system [TODO: Insert link] For an example to specify a command that can be used with the system, see [TODO: Insert link].

#### Command base type
AI4E makes available a command base class that can be used to provide own command type. It is not necessary to use it however. This base type is declared according to the extended constraints determined by the stateful messaging system. This is declaring an id and concurrency token property. These are used when performing an action on aggregates, as meantioned in [TODO: insert link]
````
public abstract class Command<TId>
{
    protected Command(TId id, Guid concurrencyToken)
    {
        Id = id;
        ConcurrencyToken = concurrencyToken;
    }

    public TId Id { get; }
    public Guid ConcurrencyToken { get; }
}

public abstract class Command : Command<Guid>
{
    protected Command(Guid id, Guid concurrencyToken) : base(id, concurrencyToken) 
    { }
}
````

### Queries
Queries are used to retrieve data of a specified type and with specified query criteria. The query handler sends a successful dispatch result that contains the queried data or a non-successful dispatch result. If a single item is queried and nothing is found, a not-found dispatch result shall be returned. When multiple results are possible, an emtpy result collection shall be returned. A query is dispatched [point-to-point](https://github.com/AI4E/AI4E/wiki/Messaging#point-to-point) usually.

#### Define a query
To declare a query, create a public class. The types name should reflect the type of data beeing queried and the query semantic. It should be suffixed by 'Query' to uniquely identify the type as query. The type should be immutable and serializable. Here the same constraints, as for commands apply. To query all users that have a name ending in a specific string, a query could look like in the following example.
````
public sealed class UsersByNameEndingInStringQuery
{
    public UsersByNameEndingInStringQuery(string literal)
    {
        Literal = literal;
    }

    public string Literal { get; }
}
````
#### Predefined queries
To ease development and reducing code to write, AI4E introduces some basic, reusable queries in combination with extensions for the dispatcher in order to dispatch these queries easily.

The `Query<T>` type is used to query a single datum of type `T` or a set of data (use `Query<IEnumerable<T>>`) without constraints. 
The `ByIdQuery<T>` type can be used to query a single datum of type `T` by specifying its id. This is used to query read models of entities. 
** TODO: Describe other predef. queries and diaspatcher extensions **

### Events
Events, formally event messages, are a natural way to inform other parts of the system about the occurancy of a spcifies event in a subset of the system. For example, the command handler can issue an event message that informs others than the command sender, that a specific action in the system was invoked and executed. Events are [published](https://github.com/AI4E/AI4E/wiki/Messaging#publish-subscribe) in general to allow multiple handlers to be informed about the event. 
**TODO**

### View extension
**TODO**

### Http-dispatch messages
Http-dispatch messages are used to forward complete HTTP-requests to a module. These types of message are used internally by the module system to implement the necessary functionality for modules to host own websites that are not known by the module host a priori.
The system of forwarding HTTP-requests is further described in [TODO: Insert link]  
[TODO: Copied over from old docu -- Review this]  
[TODO: Remove view extensions and http-dispatch messages? Http dispatch can be moved to modularity docu] 
## Message results and result data
Dispatching a message yields a dispatch result. This dispatch result is of a type implementing `IDispatchResult`. 
````
public interface IDispatchResult
{
    bool IsSuccess { get; }

    string Message { get; }
}

public interface IDispatchResult<TResult> : IDispatchResult
{
    TResult Result { get; }
}
````
[TODO: Copied over from old docu -- Review this]
## Dispatch mode
### Point to point
### Publish-subscribe
## Validation