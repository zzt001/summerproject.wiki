## Objective:  

  For this project, I programmed a client/server network application in C on a UNIX/LINUX platform.   

  I used the TCP/UDP/IP family of internet protocols via the BSD sockets application programming interface. The protocol i implemented is TFTP - Trivial File Transfer Protocol described in RFC 1350.

## Usage:  

Server run: tftpserver &  

Client read: tftpclient -r filename  

Client write: tftpclient -w filename

## Implementation requirement:  

  The protocol does not specify any error control, so the contents of the transferred files are not guaranteed to be correct. However, all data messages must be received, so lost messages must be retransmitted until they are acknowledged.  

  To detect lost messages and crashed or unavailable peers, I used time-outs. After sending a message, set a timer of duration T seconds, and wait for a reply. If the timer expires before a message	is received, a time-out has occurred.By retransmitting the last	message	sent, I	can recover from lost messages in either direction.
  (HINT: use SIGALRM to achieve this)	



