HBNet includes an optional PEER authentication system. This includes the use of generated passphrases and access control from the web service. The web service will query radioid.net when a user registers. Thus each registered user has a list of their associated DMR IDs.

### Authentication
When a PEER (hotspot/repeater) connects to HBNet, the core (hbnet.py) will query the web service and find out if the DMR ID is allowed to connect and what passphrase authentication method to use (generated, custom, or legacy passphrase). If the supplied passphrase matches the authentication method, and the supplied DMR ID is associated with a user account that is enabled, then the PEER will be authenticated.

### Generated Passphrases
Passphrase generation is set in config.py of the web service and/or the configuration file for the core (hbnet.py). There are several values that should be changed from the default values. Often, the generated passphrase for each user is very long. You can shorten the passphrase to a specific length in the configuration. 

### Administrative Functions
Navigating to **Admin > Manage Users**, you will see all registered users. Clicking on any of the users will bring up a page where you can perform administrative functions. Among them is a field labeled MMDVM Authentication Settings (Python dictionary format). This field contains all associated DMR IDs of the user, and the authentication method for each ID. 0 = generated passphrase, 1 = additional generated passphrases (used for a compromised passphrase), '' = passphrase of MASTER or PROXY, and 'passw0rd = custom passphrases. The default passphrase is 0. 