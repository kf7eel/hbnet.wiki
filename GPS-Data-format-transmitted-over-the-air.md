Various formats of GPS data transmitted by radio model.

These are my notes, hopefully they help someone else.

See [this page on Brandmeister](https://wiki.brandmeister.network/index.php/NMEA_Location_Reporting) for NMEA RMC details.

| Radio | Format |
|-------|:---:|
| Anytone D878 | NMEA RMC|
| Anytone D578 | NMEA RMC|
| Anytone D868 | NMEA RMC|
| BTech DMR 6x2 | NMEA RMC|

Example NMEA RMC output:

`
'~'~$GPRMC,015857.000,A,4519.2000,N,12127.0000,W,0.00,121.00,190121,,,A*67
`

After BPTC decoding, we find that the NMEA sentence is a UTF-16 string. Usually 3 CSBK blocks, followed by the deader, then the data blocks. Typically sent as unconfirmed UDP.