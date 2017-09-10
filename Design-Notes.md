

## Managed vs Unmanaged Servers
* Some server information belongs to AWS (instance state, type, IP address, etc.)
* Some server information belongs to Acorn (operating schedule, etc)
* Must be able to link an Acorn server with an AWS instance
    - Acorn server is primary concept, AWS instance is the implementation (sort of)
* Cache AWS instance state
    - Trying to fetch instance data from AWS whenever make a request to Acorn will add too much latency
    - Maintain cache of instance data, refreshed periodically or whenever changes are made to a particular server.
    - Looks like request to fetch instance data can take 2 - 3 seconds, so want to avoid individual user actions
      having to fetch instance data before completing the action.
    - Should we maintain this cache just in memory, or persist to database?
* Maintain bidirectional link between acorn servers and aws instances (acorn id <--> aws instance id)
    - AWS instance maintains AcornID Tag which contains Id of corresponding Acorn server
    - Acorn server maintains InstanceID property which contains AWS instance ID of corresponding aws instance.
    - Acorn servers can have the following states
      - Acorn server is considered active only if linkage is correct on both ends
      - Acorn server is considered inactive if it has not instance ID
      - Acorn servers that point to a non-existent instance are considered Widows
      - Acorn servers that point to an instance that thinks it is unmanaged or that it is managed by a different Acorn server are considered Confused widows
    - AWS instances can have the following states
      - Aws instances that have a corresponding Acorn server are considered managed (linkage correct on both ends).
      - Aws instances that have no acorn id are considered unmanaged
      - Aws instances that have an acorn id for a non-existant acorn server are considered orphans
      - Aws instances that have an acorn id for an acorn server that thinks it manages a different instance are considered confused orphans
    - Need to notify users of Widows and Orphans
    - Treat confused widows as inactive and confused orphans as unmanaged - dont do any automatic processing - force the user to correct the situation
      - Need to do it this way because if you e.g., revert to a snapshot, you are effectively creating a new instance with a new instance id.  The new instance may still be the same server, but it will have lost its linkage because its instance id has changed.  Acorn is not going to be smart enough to know what happened.
     - Acorn should prevent multiple Acorn server from having the same instance ID.
       - Cant prevent multiple instances from having same Acorn IDs - though all, or all but one, will be confused orphans
* Acorn should force AWS instances to have the same name (Name Tag value) as the linked Acorn server
    - Should automatically update instance name for any valid managed server (linkage is correct on both ends)
	  
