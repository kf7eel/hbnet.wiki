HBNet is a fork of [HBlink3](https://github.com/HBLink-org/hblink3) that extends the functionality of HBLink through several features, making it more of a usable application and less of a framework. HBNet aims to be complete and ready to use application that can be used to build and run a DMR network.

HBNet is an application designed to build and operate a DMR server, or multiple servers to form a network.

HBNet consists of 2 parts, the DMR server (hbnet.py) and the web service. The web service contains all the user/administrative functions and features, and stores the configuration of multiple DMR servers (hbnet.py). hbnet.py is the actual DMR server. This is what repeaters and hotspots connect to. The web service is also completely optional, meaning you can still have most, if not all, of the features of HBNet configured via hbnet.cfg and rules.py.

When hbnet.py starts, it requests a configuration from the web service. Multiple DMR servers can be configured and administrated through the web service. hbnet.py will need to be restarted for changes in the web service to take effect.

## Features

### User end features:

* Handles user registration and email verification

* Individual hotspot passphrases for each user

* Automatic retrieval of DMR IDs on registration

* Automatically generate talkgroup pages

* Automatically generates a script for Pi-Star setup (WORK IN PROGRESS)

* Map of currently connected peers


### Administrative features:

* Administrate multiple DMR servers through a single web service

* Optional manual approval of new users

* Multiple Admin user logins


### OpenBridge additions

* Enhanced unit call routing between connected servers. Every server known which server every subscribers is on.

* Optionally encrypt data sent over OpenBridge


### Data Gateway (APRS/SMS)

* Compatable with HBNet and original HBLink.

* Connect your server via OpenBridge or MMDVM.

* Decodes GPS positions and generates APRS positions

* Simple web dashboard



### Other features

* SQLite or MySQL backend

* APRS and SMS features (WORK IN PROGRESS)

## Miscellaneous Data Gateway Features

In an attempt to make DMR SMS more useful, the data gateway contains several unique features. Time will tell if they are useful or not.

**Bulletin Board** - The bulletin board started as a way for users to see if the gateway could decode SMS messages from their radios. Essentially, the Bulletin Board will display whatever you send to it.

**Social Status** - Social Status is an attempt to create a social media like service that can be used via SMS. Users can post to Social Status. Posts can be viewed on the dashboard, or retrieved via SMS.

**Tiny Pages** - Tiny Pages are statically retrievable pieces of information. A tiny page can be created by a user in the web service. A tiny page can be retrieved via SMS with a simple command. Potential uses include help messages, net schedule messages, or whatever you can think of.

**Hashtags** - Anytime an SMS, Social Status post, or Bulletin Board entry contain a hashtag (#), it will be listed on this page. Yet another social media like feature.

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

**N0MJS** - For creating HBLink and dmr_utils. This project not possible without him.

**IU7IGU** - For creating APRS position beaconing for PEER connections.

**IV3JDV** - For helping debug SMS in Anytone radios.

**KD7LMN** - For pointing out a critical bug.

**KB5PBM** - For helping implement support for MD-380 type radios.

**EI7IG** - For writing the page explaining MD-380 type GPS packets.

**M0GLJ** - For assisting with Motorola testing.

**G7RZU** - For creating FreeDMR and the awesome proxy script.

## Resources for DMR data

I spent many hours looking at the following for this project. You may find these links useful.

https://github.com/travisgoodspeed/md380tools/issues/160

https://jpronans.github.io/ei7ig/dmr.html

http://cloud.dstar.su/files/G4KLX/MMDVM/MMDVM%20Specification%2020150922.pdf

https://wiki.brandmeister.network/index.php/NMEA_Location_Reporting

https://forums.radioreference.com/threads/motorola-lrrp-protocol.370081/

https://forums.radioreference.com/threads/lrrp-decoding.359575/

https://github.com/polkabana/go-dmr

https://github.com/nonoo/dmrshark

https://wiki.brandmeister.network/index.php/Compressed_Location_Reporting

All of the ETSI DMR documents (ETSI 102 361-1 through 361-4).

The Shark RF forums.