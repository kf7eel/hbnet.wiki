HBNet is an application designed to build and operate a DMR server, or multiple servers to form a network.

HBNet consists of 2 parts, the DMR server (hbnet.py) and the web service. The web service contains all the user/administrative functions and features, and stores the configuration of multiple DMR servers (hbnet.py). hbnet.py is the actual DMR server. This is what repeaters and hotspots connect to. The web service is also completely optional, meaning you can still have most, if not all, of the features of HBNet configured via hbnet.cfg and rules.py.

When hbnet.py starts, it requests a configuration from the web service. Multiple DMR servers can be configured and administrated through the web service. hbnet.py will need to be restarted for changes in the web service to take effect.

## Features

## Miscellaneous Features

## Data Gateway Radio Compatibility

## Credits