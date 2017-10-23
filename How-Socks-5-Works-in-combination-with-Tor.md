# What is a proxy server?
  As context clues may provide, a proxy server is an application or a computer system that acts as a middleman between your computer and the greater internet at-large. Any web traffic that is directed through a proxy server will appear to originate from the proxy server’s IP address, not your personal address.
# What is SOCKS?
SOCKS, which is formally recognized as Socket Secure, is a protocol specifically used for proxy servers. SOCKS5 is an extension of the SOCKS protocol that supports advanced networking technologies, such as the UDP protocol and IPv6. Additionally, since SOCKS servers do not distinguish between network traffic types (such as HTTP for web browsing, SMTP for email, FTP for torrent files, etc.) they are considered to be the most flexible for proxy server protocols.

# Why would we use a SOCKS4a/5 proxy ?

 A SOCKS4a/5 proxy is used to mask your IP address in order to bypass geolocation restrictions and restrictive firewalls. So, the real question at hand is more plainly, ‘When would I use a SOCKS5 proxy?’  A proxy server assigns you a new IP address as you connect to the server, and then routes you to wherever you’re trying to go. There is some security in that. Anyone looking in will perceive your location differently due to the new IP address. However, if your main priority is to obfuscate your personal IP address for connecting to Tor or downloading torrents, then a SOCKS4a/5 proxy connection may be just what the doctor ordered!

# Introduction
This is a technical page of which  we will briefly discuss  ,as well as we will examine how the Socks works in action in combination with tor. Particularly we will detailed  step by step  how this library behave when acts as a client and trying to make a connection in a hidden service. 

# Installing RawCap and Wireshark
<a href ="https://www.wireshark.org/">Wireshark <a/> is an incredible resource when it comes to capturing and analyzing network packets or traffic. Unfortunately, on Windows, Wireshark is unable to capture packets or traffic sent from a host machine to that same host machine. This is due to the fact that such local traffic is not sent over a real network interface, but instead (in many cases) is sent over a “loopback interface”. Loopback traffic can be captured on a variety of operating systems including Linux, BSD (including MacOS),

The reason Wireshark cannot capture loopback traffic on Windows, is in part due to the fact that Winpcap relies on the network driver stack. On Windows, this stack does not expose localhost calls.

So, What do we do?

We can use a raw packet analyzer, for example <a href ="http://www.netresec.com/?page=RawCap"> RawCap </a>. RawCap can sniff any interface that has an IP address, including 127.0.0.1 (localhost/loopback). RawCap also enables you to save captured traffic as .pcap file! This means we can still use Wireshark to analyze our captures! Awesome!!

Using RawCap is easy simply execute 
> C:\> RawCap.exe.

The Tor proxy listens on 127.0.0.1:9020 thus, once we complete the packet capture using RawCap, and the contents will be  stored in a .pcap file e.g. dumpfile.pcap we will be ready to analyze the pcap file using Wireshark


# Packets 1-2: TCP Handshake and Greeting from Client

 Packets 1-3 are the TCP handshake, SYN, SYN/ACK, ACK, establishing a connection from 127.0.0.1:15049 to the Tor proxy at 127.0.0.1:9020.
  * Socks version number: 4

 Packet 2 is a "Greeting from Client", with only one bytes of data:
   * 0x01 = establish a TCP/IP stream connection
   * 0x02 = establish a TCP/IP port binding
 Packet 3 is port number, 2 bytes

<p align="center">
  <img width="800" height="550" src="https://github.com/l16h7n1n6s/sddsdssd/blob/master/Wireshark/prt1.PNG">
</p>

<p align="center">
  <img width="800" height="550" src="https://github.com/l16h7n1n6s/sddsdssd/blob/master/Wireshark/ptr2.PNG">
</p>

Packet 2 from the Tor proxy, is the ACK  indicating that it received the Greeting packet and request granted.

<p align="center">
  <img width="800" height="550" src="https://github.com/l16h7n1n6s/sddsdssd/blob/master/Wireshark/ptr4.PNG">
</p>

# Packets 4-6: Client's Connection Request

Packet 4-6 is the "Client's Connection Request", containing this data:
  * IP address, 4 bytes
  * the user ID string, variable length
  * Domain name: rmirgi5vplhqilwz.onion

<p align="center">
  <img width="800" height="550" src="https://github.com/l16h7n1n6s/sddsdssd/blob/master/Wireshark/ptr3.PNG">
</p>