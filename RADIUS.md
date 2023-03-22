# RADIUS Authentication

## Computer Network AAA notes
[Computer network AAA article](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

- the three As are authentication, authorization, and accounting.
- authentication is like your username and password to prove you are you.
- authorization is your dos and donts. 
- accounting is spying. it tracks what you did and how long you did them
- ACS is a common method of implementing AAA that involves configuring ACS and the router
- If ACS server fails the admin should use the devices local database as a backup.
- the Network Access Server (NAS) sends authentication requests to the ACS.

## RADIUS notes
[RADIUS article](https://wiki.freeradius.org/guide/Concepts)

- RADIUS is good for authentication and authorization because it flows through multiple streams of systems to find recognizable things used in the authorization method.
- RADIUS is a client-server authentication request method.
- RADIUS uses a lot of encryption, but according to bing the most popular one is EAP-TTLS-PAP.

## things I want to know more about
So this is like a virtual gate guard behind a VPN? that's at least my thoughts since its an encrypted authenticator which I'd assume would make it more secure because you can't attack something you can't see.