# Messaging
## Message types
The AI4E messaging infrastructure does not know anything about message types. Messages can be of any arbitrary type, they should be serializable when using the remote messaging system used for communication between modules.
Some extended functionality needs the messages to fulfill certain constraints. These constraints are described at the respective places.
Although it is not obligatory to use specific types of messages, it turns out to be good practice to use the following types of messages.

* Commands
* Queries
* Events
* View extensions
* Http-dispatch-messages

## Commands
Commands indicate that a specific action shall be perfomed by the message handler. The action is specified by the message type, while the message itself can specify argument for the action. In general providing a result is possible while disregarded. Commands are send point-to-point normally.

### Declaring a command
To declare a command message, create a public class that describes the action that shall be performed. It is good practice to suffix the type with 'Command' to clearly identify the type as command. The class shall be immutable to prevent a concurency conflict and should only contain the information needed to perform the specific action. A command is not responsible for validating the data that it contains. This is the job of the command handler.
For example, to perform an action to rename a user (ignoring concurrency conflicts), a possible command implementation can look like the following. 
````
// Commands should be sealed to ensure immutablility
// Commands should describe the to be performed action and be suffixed with 'Command'
public sealed class UserRenameCommand 
{
    // Command should be serializable, so the constructor parameters names 
    // must match the property names (ignoring case)
    public UserRenameCommand(int userId, string userName)
    {
        UserId = userId;
        UserName = userName;
    }

    // Commands should be immutable
    public int UserId { get; } 
    public string UserName { get; }
}
````
### The stateful messaging system
Note that the implementation above does not follow the constraints, as defined be the stateful messaging system [TODO: Insert link] For an example to specify a command that can be used with the system, see [TODO: Insert link].

### Command base type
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

## Queries
Queries are used to retrieve a value of a specified type and with specified query criteria.
**TODO**

## Events
Events, formally event messages, are a natural way to inform other parts of the system about the occurancy of a spcifies event in a subset of the system. For example, the command handler can issue an event message that informs others than the command sender, that a specific action in the system was invoked and executed. Events are published in general to allow mutliple handlers to be informed about the event. 
**TODO**

## View extension
**TODO**

## Http-dispatch messages
Http-dispatch messages are used to forward complete http-request to a module. These types of messages are used internally by the module system to implement the necessary functionality for modules to host own websites that are not known by the module host a priori.
The system of forwarding http-dispatches is further described in [TODO: Insert link]