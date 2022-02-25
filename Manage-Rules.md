This page contains contains the name, description, and all of the rule configuration for each SYSTEM on each server.

### Add Talk Group
This page will create information for a talkgroup. This information is used when generating talkgroup display pages. 

**Name** - Name of talkgroup

**Description** - Description of talkgroup

**Talk Group ID** - Number of talkgroup

**Public List** - List this talkgroup in the generated talkgroup pages. Setting to False effectively hides this talkgroup from public view.

### Add Rule to [Server]
Adds a rule to this server. Basically a graphical way to edit rules.py.

**Bridge (Talkgroup)** - Select talkgroup from dropdown list. Must already be created via Add Talk Group.

**System** - SYSTEM to apply rule to (MASTER, PROXY, PEER, OBP).

**Timeslot** - TS for the rule.

**Talkgroup number** - Number for the talkgroup. Can be different from number in Add Talk Group. **This field must contain a value.**

**Activate on start** - Activate this rule on server start.

**Timer time** - Time in minutes for timer (ON or OFF).

**Timer Type** - ON, activate rule for X minutes. OFF,  deactivate rule for X minutes.

**Trigger ON TGs** - Comma separated list of talkgroup IDs. When any of these talkgroups are keyed, this rule will activate.

**Trigger OFF TGs** - Comma separated list of talkgroup IDs. When any of these talkgroups are keyed, this rule will deactivate.

**Trigger RESET TGs** - Comma separated list of talkgroup IDs. When any of these talkgroups are keyed, this rule's timer will reset.