Acorn support the following use cases:

1.  View sortable list of servers with following info
    - name
    - project/owner
    - on/off
    - disk info?
    - start/stop schedule
    - instance type
    - ip address (public/private/elastic)
    - subnet
    - comments/notes
    - status
      - power on/off
      - linkage
        - Ok/Linked: instance.acornId = server.acornId && instance.instanceId = server.instanceId
        - Widow: server.instanceId points to nonexistant instance
        - Confused Widow: server.InstanceId == isntance.intance && server.acornId != instance.acornId
1. Turn server on/off
1. Adjust server schedule  
   - Permanently
   - Temporarily (include time period in effect)
1. Attach comments/notes to a server
1. Log changes/actions
   - user/timestemp/action(s)
1. Export inventory to csv
   - must include information needed for calculating costs
     - instance type, disk volume info, instance duty cycle
   - instance type info   
   - disk volume info
1. Manage/unmanage instances
   - display list of all AWS instances with link to acorn server.
     - This will allow us to see what unmanaged instances exist.  Could also do the same in AWS by sorting by AcornId tag.
        - Orphan: instance.acornId points to nonexistent server
        - Confused Orphan: instance.acornId == server.acornId && instance.instanceId != server.instanceId
   - Must first create server in Acorn and then attach an AWS instance to it.
     - create two-way linkage - Acorn Id <--> AWS Id
     - Acorn Id stored as a tag in AWS, used to help associate instance with servers
       - when acorn pulls instance data, it must match it up with acorn servers.  If someone reverts or recreates an instance, the instance id will change.  Dont want to rely on the name either. Acorn Id would be used to find instances that were recreated and now have a different instance id but that we want to automatically associate with an existing acorn server.