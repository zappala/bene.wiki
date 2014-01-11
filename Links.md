A link represents a unidirectional connection between two nodes in the network simulation. It contains an address, a starting node, and an ending node. In addition, the link specifies a maximum queue length, bandwidth, and propagation delay.

To create a link, call:

```
Link(address,startpoint,endpoint,queue_size,bandwidth,propagation)
```

The address is an integer, and the startpoint and endpoint are node objects. The queue size is given in terms of packets, the bandwidth in terms of bytes per second, and the propagation delay in terms of seconds.

## Handling Packets

By convention, any object can be given a packet to handle using its *handle_packet()* method. When the handle_packet() method is called on a link, it checks if there is room in the link queue. If the queue is full, the packet is dropped. Otherwise, the link checks if it is busy transmitting a packet, and if so it adds the packet to its queue. Finally, if the link is idle, it transmits the packet on the link. It does this by computing the time the packet will arrive at the other end of the link and scheduling an event for this arrival time. It also schedules an event when the link will no longer be empty, so that it can transmit the next packet.
