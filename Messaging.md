The messaging service is used to decouple components that need an action done (message dispatchers) and those that actually execute the requested action (message handlers). For example, a controller that needs to query a specific read-model does not need to know who delivers it. The pattern consists of three parts mainly.
1. A message type
2. A message handler
3. One or multiple components that dispatch the message

## Message type
The message type is a type that specifies the structure of a message (the information that are sent to the handler). The most important part the message type defines is the type information itself. The messaging system dispatches messages to handlers according to the message type.

## Message handler
A message handler handles a specific type of message (and all messages of a derived type) and executes the actions specified by the message type. It is possible to return a result and error messages in a request-reply manner.

## Message sender
The message sender is the component that instructs the messaging system to actually dispatch a message of a specific type. There are several options available that controls the operation of the message dispatchers, like an option to [publish](../Message-dispatch#publish-subscribe) messages to mulitple handler instead of dispatching it to a single handler.
