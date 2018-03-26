# Dispatch result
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
