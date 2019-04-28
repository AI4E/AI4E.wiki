[TODO: Intro]  
Message handlers are the components that receive messages and perform further actions in context of the received message.
## Message handler pattern
[TODO: The docu is to in sync with the latest changes]  
Create a public class that defines the message handler. In order that the system recognizes the type as message handler, a set of conditions have to be met. The class name must either be suffixed with the term 'Handler' or declare an attribute of type `MessageHandlerAttribute`. The default option is to inherit from the `MessageHandler` base type in order to get all standard functionality. The type must not be marked with the `NoMessageHandlerAttribute`. The constructor can be used to inject services.
The following type should give an idea of how a message handler type has to be defined.

````
// Actually the attribute is unnecessary because the type is suffixed with Handler 
// and it inherits from MessageHandler. This just gives the idea on how to define it with the attribute.
[MessageHandler]
public sealed class UserCommandHandler : MessageHandler
{
    private readonly IUserStore _userStore;

    public UserCommandHandler(IUserStore userStore)
    {
        _userStore = userStore;
    }

    [ ... ]
}
````

### Handling methods
A single type can handle multiple message, each within its dedicated method. To handle a message of a specific type, the public method must be called exactly `Handle`. The first parameter defines the type of handled message.
An example for a handling method to handle a message of type `UserCreateCommand` is shown below.

````
public sealed class UserCommandHandler : MessageHandler
{
    private readonly IUserStore _userStore;

    public UserCommandHandler(IUserStore userStore)
    {
        _userStore = userStore;
    }

    public void Handle(UserCreateCommand message)
    {
        var user = new User(message.Id, message.UserName);
        _userStore.Store(user);
    }
}

````

### Asynchronous handling methods
Its possible to define asynchronous handling methods instead of synchronous ones. The same rules apply as for the synchronous methods, with the exception that the method must be named `HandleAsync` and must return an instance of `Task` or `Task<T>`. The example above can be rewritten to use an async handling method like in the following snippet.
````
public sealed class UserCommandHandler : MessageHandler
{
    private readonly IUserStore _userStore;

    public UserCommandHandler(IUserStore userStore)
    {
        _userStore = userStore;
    }

    public async Task HandleAsync(UserCreateCommand message)
    {
        var user = new User(message.Id, message.UserName);
        await _userStore.StoreAsync(user);
    }
}

````

### Return values and exceptions
Each message handler returns an instance of type `IDispatchResult` either implicitely or explicitely. This value is returned to the caller of the dispatcher. When the handling method does not return a value that can be converted to an instance of `IDispatchResult` or `Task<IDispatchResult>` in the case of an asynchronous handling method, the system provides ones. It depends on the result type, what dispatch result the system assembles as indicated in the following table.

| Return type (async return type) | Exception occured | Dispatch result |
| --- | --- | --- |
| void (Task) | no | SuccessDispatchResult |
| void (Task) | yes | FailureDispatchResult including the exception message |
| T (Task&lt;T&gt;) | no | SuccessDispatchResult<T> that contains the result |
| T (Task&lt;T&gt;) | yes |  FailureDispatchResult including the exception message |
| IDispatchResult (Task&lt;IDispatchResult&gt;) or a type convertible to IDispatchResult | no | The returned dispatch result |
| IDispatchResult (Task&lt;IDispatchResult&gt;) or a type convertible to IDispatchResult | yes | FailureDispatchResult including the exception message |

To define the dispatch result explicitely, the handling method has to return `IDispatchResult`, an interface that derived from `IDispatchResult` or a type that implements `IDispatchResult`. In the case of an asynchronous handling method, any of these possiblities must be wrapped in a task object. The `MessageHandler` base type defines conventience methods that can be used to return dispatch results. The following example shows how to handle a `UserRenameCommand` message with explicit exception handler logic. Note however that this is verbose and it's exactly the purpose of the stateful message handlers to prevent this.

 ````
public sealed class UserCommandHandler : MessageHandler
{
    private readonly IUserStore _userStore;

    public UserCommandHandler(IUserStore userStore)
    {
        _userStore = userStore;
    }

    public async Task HandleAsync(UserCreateCommand message)
    {
        var user = new User(message.Id, message.UserName);
        await _userStore.StoreAsync(user);
    }

    public async Task HandleAsync(UserRenameCommand message)
    {
        User user;

        // In practise use stateful message handlers.
        try
        {
            user = _userStore.LoadAsync<User>(message.Id);
        }
        catch (EntityLoadFailure) 
        {
            return EntityNotFound<User>(message.Id);
        }

        // In practise use stateful message handlers.
        try
        {
            await _userStore.StoreAsync(user);
        }
        catch (ConcurrencyException)
        {
            return ConcurrencyIssue(;
        }
        catch (Exception exc)
        {
            return Failure(exc);
        }

        return Success();
    }
}

````

### Injecting services into handling methods
[TODO: This is not correct any more!]   
Services cannot only be injected into the constructor but also in the handling methods directly. This is done be addind an argument that defines the to be injected service after the message argument. This argument must be decorated by the `InjectServiceAttribute`. The following example should give an idea of the principle.
```
public sealed class UserCommandHandler : MessageHandler
{
    private readonly IUserStore _userStore;

    // It can be used both, constructor and method injection.
    public UserCommanHandler(IUserStore userStore)
    {
        _userStore = userStore;
    }

    public async Task HandleAsync(UserCreateCommand message, 
                                  [FromServices] IEmailSender emailSender)
    {
        try
        {
            var user = new User(message.Id, message.UserName);
            await _userStore.StoreAsync(user);

            emailSender.SendSuccess(message.Id);
        }
        catch (Exception exc)
        {
            // In practice its better to put email-sending in its own event handler.
            emailSender.SendFailure(message.Id, exc.Message); 
            throw;
        }
    }
}
```
### Dispatch context
## Configuration
## Validation
## Storage aware message handlers
## Manually registering message handlers