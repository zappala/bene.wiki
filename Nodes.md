A node represents a host or a router in the network simulation. It contains a list of links, a set of protocol handlers, and a forwarding table. The main functions of the node are to (a) receive packets that are addressed to it and (b) forward packets that are destined for other nodes.

To create a Node, call:

```
Node(hostname='n1')
```

The hostname argument provides a name to identify the node. There is currently no functionality similar to DNS that provides mapping of host names to addresses.

## Links

```
add_link(link)
delete_link(link)
```

Adds or delete link for the node.

## Protocols

```
add_protocol(protocol,handler)
delete_protocol(protocol):
```

Add or delete a protocol handler. A _protocol_ is a string identifier and a _handler_ is an object. When a packet arrives at its destination, the protocol field in the packet specifies which handler object should be called. The node calls the receive_packet()* method on this object.

## Forwarding Table

```
add_forwarding_entry(address,link)
delete_forwarding_entry(address,link)
```

Add or delete a forwarding entry for the node. The forwarding entry is given by an integer _address_, and specifies which _link_ object should be used to reach that address.

## Handling packets

By convention, any object can be given a packet from its upper layer protocol using its *send_packet()* method. Likewise, any object can be given a packet from its lower layer protocol using *receive_packet()* method. When the *send_packet()* method is called on a node, it forwards the packet based on the packet's destination address and the node's forwarding table. When the node's *receive_packet()* method is called, it first uses the destination address to determine if the packet belongs to this node, and if so, the *receive_packet()* method is called on upper layer protocol, based on the protocol field in the packet. Otherwise, the node forwards the packet toward its destination.
