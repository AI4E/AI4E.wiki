# Messaging
The "messaging pattern" is used to decouple components that need an action done (message dispatchers) and those that actually execute the requested action (message handlers). For example, a controller that needs to query a specific read-model does not need to know who delivers it. The pattern consists of three parts mainly.
1. A message type
2. A message handler
3. One or multiple components that dispatch the message

## Message type
The message type is a type that specifies the structure of a message (the information that are sent to the handler). The most important part the message type defines is the type information itself. The messaging system dispatches messages to handlers according to the message type.

## Message handler
A message handler handles a specific type of message (and all messages of a derived type) and executes the actions specified by the message type. It is possible to return a result and error messages in a request-reply manner.

## Message sender
The message sender is the component that instructs the messaging system to actually dispatch a message of a specific type. There are several options available that controls the operation of the message dispatchers, like an option to [publish](https://github.com/AI4E/AI4E/wiki/Messaging#publish-subscribe) messages to mulitple handler instead of dispatching it to a single handler.

## Dispatch options
### Dispatch values
The `DispatchValueDictionary` is simply a key-value list that stores meta information about the message or the dispatch that can be accessed in either the message handler and the message processors (see [TODO: Add link]).

### Point-to-point
If the publish parameter is set to true, the dispatcher does a point-to-point dispatch. This is the default case when using the extension methods. For a single message type, multiple handlers can be registered. When this is the case, the dispatcher uses the **latest handler**. This is the handler that was registered at last with the condition that is was not registeres before. This means if a handler is registered twice, it will not change its position in the priority list. Of no handler is available for the specified type of message, the dispatcher tries to find a handler of the message's base type, repeating the logic described. If no handler is present in the complete type hierarchy, this is a failure and a 'DispatchFailureDispatchResult' is returned.

### Publish-subscribe
To send a message to all registered handlers, set the publish parameter to true. The dispatcher will send the message not only to all handlers for the specified message type but also for the message's base types, down the type hierarchy to System.Object. The dispatch results of all handlers are aggregated and returned. If no handler is found on the scanned type hierarchy, this is a success and a 'SuccessDispatchResult' is returned.

## Dispatch result
Dispatching a message yields a dispatch result. This is of a type implementing IDispatchResult. 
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
