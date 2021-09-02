All the other blueprints and notes about advanced node useage



# Custom Context Actor

The main InteractML [Blueprint Nodes] have an advanced setting for enabling a special extra pin for specifying the Actor the node is running in the context of.  The "Context Actor" is needed as a place to store information shared between different nodes in a ML graph as it runs (parameters, models and training sets).  Normally this is obtained automatically from the Actor the graph is running inside of, but there are cases where this isn't possible (mainly when using nodes within custom Blueprint Library functions).  Enabling this pin allows an actor to be explicitly specified.