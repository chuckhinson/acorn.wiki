Some (many?) of these constraints are driven by the author's desire to experiment with different approaches and are not driven by any sort of customer of user need.

* Must account for the fact that AWS instance data can be modified outside of the app.
    - Must minimize constraints on instance data in order to be managed.  
      - Acorn should not store its server attributes as instance Tags since we cant prevent a user from changing the Tag data in such a way that would result in invalid state for Acorn.  
      - Should not require AWS console users to populate certain Tags in order to be managed by Acorn
      - Assumes not all instances will be managed by Acorn
    - Acorn should be robust in dealing with mismatches between AWS instance data (Tag values) and its own data.
      - Should always validate linkage and refuse to manage an instance if the linkage data is not correct.
* Must offer a RESTful API
* Use Node JS for app server
* User Angular for front-end UI
* Link with AD for authn and authz
* Limit use of AWS Access keys and avoid storing unencrypted access key in Acorn db
    - treat access key like passwords - should never be stored unencrypted.
