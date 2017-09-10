## Resources

* acon/servers
   - GET - gets list of servers
       - returns Server Inventory Document
       - supports query commands for search - search on name, state, others?
	   - support query param to output format needed for ODC spreadsheet
   - POST - post Server Launch Document (with template AMI ID) to launch new server
        - returns Server Detail Document including correlation ID for outstanding operations so
		  we can poll progress.
* acon/servers/{serverId}
   - GET - gets server details
   - POST - Server Command Document to start/stop/reboot, update or revert to snapshot
        - possibly post to acon/servers/serverId/control instead
   - DELETE - terminate instance
* acon/servers/{serverId}/schedule (GET/PUT)
* acon/servers/{serverId}/notes (GET/PUT)
* acon/servers/{serverId}/log (GET only)
* acon/instances/ (GET only)
    - GET - returns list of all AWS instances, document includes managed/orphan status.
          - May be filterable by managed/orphan status
 
* acon/snapshots
   - GET - returns Snapshot Inventory Document
   - POST - post Snapshot Command Document to create new snapshot
* acon/snapshots/{AmiId}
   - GET - return Snapshot Detail Document
   - DELETE - deletes snapshot
 
* acon/templates
   - GET - returns Template Iventory Document
   - POST - post Tempate Command Document to create new template
* acon/templates/{AmiId}
   - GET - return Template Detail Document
   - DELETE - delete template

* acon/cache
   - GET return status of caching
   - POST - post cache refresh command to cause cache update to happen now 
 
* acon/reports/namingViolations
   - GET returns list of naming violations
     - list any AWS resourc that looks like an orphan
 

## Document types
 
* Discovery Document:
   - Self URL
   - Server Inventory url
   - Snapshot Inventory url
   - Tempalte Inventory url
   - Webapp url

 
* Server Inventory Document
    - list of servers with  at least top level details included in each entry
* Server Detail Document
    - Complete list of attributes for the server
* Server Command Document (posted to server instance)
    - contains command plus supporting data
        - START, 
	- STOP, 
	- REVERT TO SNAPSHOT - name of snapshot
	- UPDATE ATTRIBUTES - list of attributes to be updated with corresponding values
    - Server Detail Document should include indication of any in-progress operation.  Probably want
    to allow only one operation at a time.
* Server Launch Document	
   - Document containing template AMI ID and any additional data needed to launch an instance
* Instance Inventory Document
    - List of aws instances including managed/orphan status

* Snapshot Inventory Document
   - list of snapshots known to the system (have to determine how we tell which AMIs are snapshots vs templates)
 
* Snapshot Command Document
   - Data necessary to create a snapshot - InstanceId, name and description

* Snapshot Detail Document
   - Details for a snapshot 