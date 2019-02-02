SDaaS organizes its run in "activities". An activity is a sort of a transaction to store information into a 
named graph. It stores in the named graph both data and metadata according the language profile.

When it SDaaS starts an activity, it assigns to it an unique id and creates a sub directory in the SD_CACHE
directory containing:

- a directory named "in" to store a copy of all input resources required by the activity
- a directory named "out" to store a one or more RDF files to be stored in the graph.db
- a file prov.ttl that contains metadata about the activity

Depending from the activity other files/directory will be created. If the activity succeed and the debug is not 
active, the whole directory is deleted. If some error occurrs the activity directory is retained for
*post mortem* investigations, the same happens if the debug is active.

The module activity contains some code to manage activities.

