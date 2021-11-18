HBNet is an application designed to build and operate a DMR server, or multiple servers to form a network.

HBNet consists of 2 parts, the DMR server (hbnet.py) and the web service. The web service contains all the user/administrative functions and features, and stores the configuration of multiple DMR servers (hbnet.py). hbnet.py is the actual DMR server. This is what repeaters and hotspots connect to. The web service is also completely optional, meaning you can still have most, if not all, of the features of HBNet configured via hbnet.cfg and rules.py.

When hbnet.py starts, it requests a configuration from the web service. Multiple DMR servers can be configured and administrated through the web service. hbnet.py will need to be restarted for changes in the web service to take effect.

## Features

## Miscellaneous Features

## Data Gateway Radio Compatibility

### Confirmed working:
Actually tested

 | Radio | GPS | SMS Decode | SMS Encode |
 |-------|:---:|:---:|:---:|
 | Anytone D878| YES | YES | YES |
 | Anytone D578| YES | YES | Most Likely |
 | BTech DMR-6x2 | YES | Most likely | Not Tested |
 | MD-380 (MD380tools, no GPS) | - | YES | WIP |
 | MD-380 (stock firmware, GPS) | YES | Most likely | Not Tested |
 | MD-390 (stock firmware) | YES | YES |  Not Tested |
 | Retevis RT73* | YES | YES |  Not Tested |
 | Ailunce HD1 | YES | YES |  Not Tested |
 
 *RT73 must have unconfirmed data setting enabled.

### Highly suspected to work:
Not tested yet, but will most likely work.

 | Radio | GPS | SMS Decode | SMS Encode |
 |-------|:---:|:---:|:---:|
 | Anytone D868 | Most likely | Most Likely | Most Likely |
 | TYT MD-2017 | Most likely | Likely | Unknown |
 | TYT MD-9600 | Most likely | Likely | Unknown |
 | Retevis RT8 | Most likely | Likely | Unknown |
 
 
### Tested, but with issues.
  Tested, but with bugs present.
  
 | Radio | GPS | SMS Decode | SMS Encode 
 |-------|:---:|:---:|:---:|
 | Alinco DJ-MD5TGP | WIP | Most likely | Not Tested |
 | Motorola DP3601| WIP | WIP | Not Tested |


### Would like to test:

Connect Systems GPS enabled radios

## Credits