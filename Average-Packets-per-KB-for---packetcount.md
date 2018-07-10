(This average is calculated from Gatling tests, in a server with high traffic.)

By average 3 packets was 1 KB.
3000 packets = 1 MB
150 000 packets = 50 MB
300 000 packets = 100 MB
600 000 packets = 1 GB

This is useful to know when separating rolling files by number of packets, using -c or --packetcount. 