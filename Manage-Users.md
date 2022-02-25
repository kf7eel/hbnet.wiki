This page lists all of the registered users. Clicking on any of the usernames will open a page.

### Administrative Functions
Each user page contains several options to modify the user.

The first box displays a list of all known DMR IDs associated with the user, and the generated passphrase for each ID. This is created from the MMDVM Authentication Settings field.

**Update from RadioID.net** - This will get any changes from radioid.net. To be used if a user adds a new DMR ID. User also has this button in **Settings > Edit Profile**.

**Send user email** - Send the user an email (if configured).

**View user auth log** - View this user in the authorization log (MMDVM connection only, does not apply to APRS/data).

**Give admin role** - Give user admin rights. User will be able to do everything that admin can do.

**Delete user** - Deletes user.

**Enable/Disable** - If user is disabled, they will not be able to login. MMDVM connections will also be rejected (if configured). Does not effect APRS at this time.

**Portal email** - Email address associated with account. Can be changed.

**Portal username **- Username. Can be changed. **Username must be a callsign.** This is used to query radioid.net and for a lot of other functions that depend on a call sign. If username is not a callsign, querying radioid.net will fail. This can cause problems down the road. If you just want to create a user that does not use any type of radio service, such as an admin only user, the username can be anything.

**Portal password** - Password used to login to web service. Can be changed.

**MMDVM Authentication Settings** - All associated IDs of a user, and what authentication method to use. See [PEER Authentication](https://github.com/kf7eel/hbnet/wiki/Peer-Authentication#administrative-functions).

**Notes** - Notes on each user viewable to admins only.

**APRS Settings** - Stored APRS settings of registered users. In Python dictionary format.





