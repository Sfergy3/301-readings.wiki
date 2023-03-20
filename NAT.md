# Network Adress Translation

## notes from Nat reading

[NAT article](https://docs.google.com/document/d/13nKGdR-5hiUzKSJ8ioCcdrxlF-xY_6SrEAW0VjVQmVY/edit?usp=sharing)

- NAT tanslates IP addresses from private to public so that it can get internet access on their local network.
- NAT deals with IP addresses on the network, putting it on layer 3 of the OSI model.
- when there are no more IP addresses left in the IP pool the packets are dropped. 
- when a packet is dropped Internet Control Message Protocol (ICMP) is sent to the destination in place of the packet to deliver a host unreachable message.
- there are four listed disadvantages of NAT, those being:
1. translation results in switching path delays.
2. Some apps won't work with NAT on
3. effects Tunneling protocols such as IPsec
4. router must tamper with port numbers due to nat.

## things I want to know more about
most of the idea of this doesn't seem very vulnerable to me, how would a hacker go about breaching this type of network?