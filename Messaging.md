# Messaging
The "messaging pattern" is used to decouple actors (or senders/dispatchers) from reactors (or handlers). For example, a controller that needs to query a specific read-model does not need to know who delivers it. The messaging pattern can be consumed throw the interface IMessageDispatcher that is typically registered in the IOC-container.
````
public interface IMessageDispatcher
{
    Task<IDispatchResult> DispatchAsync<TMessage>(
        TMessage message, 
        DispatchValueDictionary context, 
        bool publish, 
        CancellationToken cancellation = default);

        
    Task<IDispatchResult> DispatchAsync(
        Type messageType, 
        object message, 
        DispatchValueDictionary context, 
        bool publish, 
        CancellationToken cancellation = default);

        
    IHandlerRegistration<IMessageHandler<TMessage>> Register<TMessage>(
        IContextualProvider<IMessageHandler<TMessage>> messageHandlerProvider);
}
````
## Dispatching a message
For dispatching a message, on of the two 'DispatchAsync' methods or one of the several convenience exensions methods can be called. Other than the message, the dispatcher receives an instance of type 'DispatchValueDictionary' and a boolean parameter.

### Dispatch values
The 'DispatchValueDictionary' is simply a key-value list that stores meta information about the message or the dispatch that can be accessed in either the message handler and the message processors (see [TODO: Add link]).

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
