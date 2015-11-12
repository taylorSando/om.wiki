# Top Level View
## App, View, Remotes
Components are Views
Can talk about them before even talking about state

They are javascript classes, defined by defui.
Has a single Object method called render, which is used by React

om factory takes component and returns a function which takes two arguments, a props argument, and a children argument. 

Adding state
Global state is bad, and hard to manage

Components are decoupled from state, they only request data, or make specific write requests.  Mediated by the Reconciler.

Protocol of Client Server (READ/MUTATE)
Data Format: EDN

Dealing with this protocol is mediated by Parsing.

Parser Takes a read, mutate argument

The function returned by parser is a function that takes an environment, and query expression.  It evaluates it using the read and mutate functions.


