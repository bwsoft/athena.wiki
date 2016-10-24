## Networking

* **DatagramSocket**: Send a DatagramPacket with data and an InetAddress. Receive data via a DatagramPacket that is wrapping around a byte array. DatagramSocket is typically unconnected. A connected DatagramSocket can reduce the security check overhead imposed by SecurityManager. On the receiving side, DatagramSocket is typically bound to a socket. DatagramSocket receive is blocked until a Datagram is received or unti SO_TIMEOUT is reached.  
* **MulticastSocket**: Use multicast address (Group D of IP) to communicate among joined groups. It utilizes IGMP protocol amoung routers to forward packets among different network segments. Receiving needs to join the group to receive data or leave the group to stop the subscription. Set TTL appropriately to take into consideration of router forward need. 
* **java.nio.channels.DatagramChannel**: Use send or receive a ByteBuffer to communicate among network peers. To be in the multicast setup, the InetAddress has to be a group D of IP. DatagramChannel needs to be opened, then the socket options need to be set correctly. It contains the configuration of IP_MULTICAST_TTL, SO_ADDRESSREUSE, SO_TIMEOUT, SO_SNDBUF, SO_RCVBUF, IP_MULTICAST_IF. It can be bound to a local SocketAddress and it can connects to a remote SocketAddress. It is selectable. 
* **ServerSocket and Socket**: ServerSocket accepts a connection and communicate with client via a private Socket. Client uses Socket to connect to a server. 
* **ServerSocketChannel**: Use accept to create a SocketChannel. Use bind to bind to a local address once opened. 
* **SocketChannel**: Use write or read to send and receive a ByteBuffer. The write side or read side can be shutdown if needed. A -1 on read indicating the EOS and OP_READ is also fired. Use bind to bind to a local address once opened. Use connect to connect to the remote host. Use finishConnect to react to OP_CONNECT in non-blocking mode. finishConnect can exception out if error encountered in establishing the connection.  
* **Selector**: Selector is opened. A selectable channel can register in the Selector with an interest-set. A SelectionKey is returned upon registration. When an IO event is ready, the select call will be returned and the selectedKeys() returns a set of SelectionKey that are interested in the event. SelectionKey's readyOps() contains the interest-set of the event.  
* **SelectionKey**: It contains the interest-set, the channel, and the attachment if any. A close on the channel will deregister the SelectionKey in the Selector. It is good to cancel the SelectionKey also by invoking the cancel() of the SelectionKey. The interest set can be one of OP_ACCEPT, OP_CONNECT, OP_WRITE, OP_READ.

The network address class:

* InetAddress
* InetSocketAddress
* NetworkInterface

## File

FileSystems creates FileSystem that can generates a Path to be used by Files. Files contains all file system related operations such as copy, move, delete, createDir etc. It contains the operation to test if file exists, if it is a directory ... It can use NewBufferReader() or NewBufferWriter() to open a BufferReader or a BufferWriter of a file. It can use lines() to return a Stream<String> of all lines in a file. It can use list() to return a Stream<Path> to list all file elements in a dir.

A FileChannel can be opened with a Path. The FileChannel can be mapped to a MappedByteBuffer as a memory mapped file. The OS will ensure the update to the memory is persisted to the disk.  