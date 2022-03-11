The data gateway can be used with FreeDMR or HBLink. You don't need to switch to HBNet to use the data gateway. The HBNet web service also functions as a dashboard.

### FreeDMR and HBLink
1. Change mode in the web service configuration to DASH_ONLY. This will hide all of the non relavent things and only display options and pages relavent to DMR data. This option is designed for use with FreeDMR and HBLink. If you are using the data gateway with HBNet, set mode to FULL.

2. Create a server configuration by going to Admin > Manage Servers, then Add Server Config. Enter a name for your gateway and a server secret. Both off these will be added to your data_gateway.cfg file. Dashboard URL, host, and unit call timeout do not apply to the dara gateway. Finish filling out the fields to your needs. The defaults should be OK. Click Save. Once you are back at the Manage Servers page, click on the name of the server you just created. Then go to "Add options for data gateway".

### Miscellaneous Data Gateway Features

In an attempt to make DMR SMS more useful, the data gateway contains several unique features. Time will tell if they are useful or not.

**Bulletin Board** - The bulletin board started as a way for users to see if the gateway could decode SMS messages from their radios. Essentially, the Bulletin Board will display whatever you send to it.

**Social Status** - Social Status is an attempt to create a social media like service that can be used via SMS. Users can post to Social Status. Posts can be viewed on the dashboard, or retrieved via SMS.

**Tiny Pages** - Tiny Pages are statically retrievable pieces of information. A tiny page can be created by a user in the web service. A tiny page can be retrieved via SMS with a simple command. Potential uses include help messages, net schedule messages, or whatever you can think of.

**Hashtags** - Anytime an SMS, Social Status post, or Bulletin Board entry contain a hashtag (#), it will be listed on this page. Yet another social media like feature.

## Data Gateway Radio Compatibility

### Confirmed working
Actually tested

 | Radio | GPS | SMS Decode | SMS Encode |
 |-------|:---:|:---:|:---:|
 | Anytone D878| YES | YES | YES |
 | Anytone D578| YES | YES | Most Likely |
 | BTech DMR-6x2 | YES | Most likely | Not Tested |
 | MD-380 (MD380tools, no GPS) | - | YES | YES |
 | MD-380 (stock firmware, GPS) | YES | Most likely | Most likely |
 | MD-390 (stock firmware) | YES | YES |  Most likely |
 | Retevis RT73* | YES | YES |  Not Tested |
 | Ailunce HD1 | YES | YES |  Not Tested |
 
 *RT73 must have unconfirmed data setting enabled.

### Highly suspected to work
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


### Would like to test

Connect Systems GPS enabled radios


### APRS TOCALL
In December of 2020, the project was granted a TOCALL of **APHBLx** by Bob Bruniga (WB4APR), founder of APRS. The TOCALL field in APRS is used to identify the hardware of software of the sending station. See the official list at [http://www.aprs.org/aprs11/tocalls.txt](http://www.aprs.org/aprs11/tocalls.txt).

The following designate where GPS positions originated from.

**APHBL3** - Originating form an HBLink or HBNet network.

**APHBLD** - Originating via DMRLink (now defunct, see [https://github.com/kf7eel/DMRlink](https://github.com/kf7eel/DMRlink