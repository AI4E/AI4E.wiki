# Welcome to the AI4E wiki
This is the documentation of the 'Application Infrastructure for the Enterprise' (AI4E) library.
The library extends Asp.Net Core with functionality needed in medium to larger sized enterprise applications.

## Messaging pattern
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
* Get all aggregates of a specified type (This is currently unimplemented)
* Get a single aggregate by its type and id

With the exception of retrieving an aggregate by its type and id, the entity store does not support querying at all. Therefore it is possible to use liteweight (No-SQL-) databases as backing store.

### Data store
In conjunction to the entity store, the data store is general purpose. It supports storing and querying data of any type with any query supported by the underlying store. Transactions are currently not supported and its debatable if they are ever implemented.

## Modularity
TODO

## Example

The following small expample shoes the basic usage of the messaging pattern and the entity store.

````
public sealed class AddProductToCartModel
{
    public Guid Id { get; set; } // Id of the cart
    public Guid ConcurrencyToken { get; set;} // The concurrency token to support optimistic concurrency
    public Guid ProductId { get; set; }
    public int Quantity { get; set; }
}

public sealed class CartAddProductCommand : Command
{
    public CartAddProductComand(Guid id, Guid concurrencyToken, Guid productId, int quantity) 
        : base(id, concurrencyToken)
    {
        ProductId = productId;
        Quantity = quantity;
    }

    [ValidateNonDefault]
    public Guid ProductId { get; }

    [ValidateNonNegative]
    public int Quantity { get; }
}

// Cart controller
[HttpPost]
public async Task<IActionResult> AddProduct(AddProductToCartModel model)
{
    // This is only to show the principle. In production, use Auto-Mapper instead.
    var command = new CartAddProductCommand(model.Id, model.ConcurrencyToken, model.ProductId, model.Quantity);
    var commandResult = await MessageDispatcher.DispatchAsync(command);

    // This only shows the basic usage and is further abstracted away with extension methods
    if(commandResult.IsSuccess)
    {
         return RedirectToAction("Index", new { id = model.Id});
    }

    return null;
}

public sealed class CartCommandHandler : MessageHandler<Cart>
{
    [ ... ]

    public async Task<IDispatchResult> Handle(
        CartAddProductCommand command, 
        [FromServices] IReferenceResolver referenceResolver)
    {
        var cart = Entity;
        var product = await referenceResolver.ResolveAsync<Product>(command.ProductId);
        
        if(product is null)
        {
            return EntityNotFound<Product>(command.ProductId);
        }

        cart.AddProduct(product, command.Quantity);

        return Success();
    }
}

public sealed class Cart : AggregateRoot
{
    [ ... ]

    public void AddProduct(Product product, int quantity)
    {
        [ ... ]
    }
}
````
