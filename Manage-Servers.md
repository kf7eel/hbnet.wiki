## Introduction

Multiple DMR servers can be managed from the HBNet Web Service. This pages describes the **Manage Servers** page in HBNet.

When adding a new server configuration to HBNet, it is important to remember that certain options, such as file paths and port numbers, are relative to the DMR server to which the configuration has been requested.

You will also notice that the default values for a server configuration are identical to the example configuration file from hblink. Every aspect of a server configuration can be managed in the web service, however there are 2 sections in the configuration file that you will need to modify (**[LOGGER]** and **[WEB_SERVICE]**).

## Configuration

### Server

The first box of options contains items not found in "original hblink".

**Server Name:** Name of DMR server. **Must match THIS_SERVER_NAME in hbnet.cfg**.

**Server Secret:** Password used by DMR server to download configuration at startup. **Must match SHARED_SECRET in hbnet.cfg**

**Dashboard URL:** URL of dashboard, such as HBMonitor2. This link is displayed to users.

**Host:** IP address/DNS name of server. This value is used in the generation of a setup script for users and is displayed on the Pasphrase page. **Leave blank to hide server from public pages.** Uses for this would include the data gateway, where users don't need to connect directly to it.

**Unit Call Timeout:** Amount of time in seconds to keep track of where each individual DMR ID is located. This is for private call (unit call) routing. When a DMR ID times out, HBNet will "flood" all SYSTEMS that have unit calling enabled.

**Misc Options:** Miscellaneous options for HBNet. Data gateway can be configured from this.

**Notes:** Internal note displayed to admin users about server.

**Public Notes:** Note displayed to users on Passphrase page about server.