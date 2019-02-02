sdaas organize its run in "activities". An activity is a sort of a transaction o a store information into a 
named graph. It stores in the named graph both data and metadata according tke language profile.
It terminates with success or with failure.
On success the named graph can be considered consistent with the desiderata. 
The rollback is is not guarantee.


When it sdaas starts an activity, it assigns to it an unique id and creates a sub directory in the SD_CACHE
dir containing:

- a directory named "in" to store a copy of all input resources required by the activity
- a directory named "out" to store a one or more rdf files to be stored in the graph.db
- a file prov.ttl that contains metadata about the activity

The module activity contains some helpers to manage activities.

