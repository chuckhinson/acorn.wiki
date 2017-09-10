Want to avoid storing AWS access keys in Acorn db (or on file system accessible to Acorn app)
* Two classes of users - admins and regular.
    - Admin users will have AWS console user accounts and will have their own access keys
    - Regular users do not have AWS console accounts, so we'll need to have an Access Key that Acorn will use to access the AWS API for actions performed by regular users.
      - regular users probably limited to turning on servers.  They can do other things in acorn, but those things wont directly manipulate AWS resources.
* Minimize possibility of users using Acorn to do things in AWS that they couldnt do directly from the AWS console.
* Need to accommodate fact that access keys need to be rotated.
* Must treat Access Keys the same as password - can never be stored in plain text.
    - Can we use the user's password to encrypt/decrypt their AWS access key - store encrypted access keys in acorn db.  When user logs in, use their password to decrypt access key and keep in memory for length of user's log in session.
    - When we roll keys, how does the user switch to the new key?  
      - Admin users can copy paste from AWS console.
      - Regular users shouldnt know about this.
        - Maybe app has tool where admin can copy/paste new access key into app (stored in memory) and then as regular users log in, the app will grab the new key and update the user's profile with the new key (encrypted with the user's password).
        - Have to deal with issue where app restarts.  Will have to allow key lifespans to overlap.  
        - Also have to deal with issue where some users log in infrequently and miss the key roll.
    - Look into password vault like the one used with JBoss - still stored in db encrypted, but encryption key is stored on server in file only visible to process that runs acorn.  


* In order to evaluate security impacts, here is a list of possible AWS API operations:
    - For basic functionality:
      - Get list of instances
      - Change instance Name tag value
      - Change instance AcornId tag value
      - Turn instance on
      - Turn instance off
    - For 'advanced'/future functionality
      - Launch instance from AMI
      - Terminate instance
      - Create AMI
      - Delete AMI
      - Get list of snapshots
      - Delete snapshots
      - Get list of volumes
     - Probably fair to assume that other 'get list of xxx' operations will get added over time as we expand the amount of detail displayed in the UI (subnets, volume names, etc.).