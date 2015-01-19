# Format

To configure a network, use the following format:

    # n1 -- n2
    #
    n1 n2
    n2 n1
    
    # link configuration
    n1 n2 10Mbps 10ms
    n2 n1 10Mbps 10ms

The first set of lines configures the connectivity of the network. Each line lists a node and then a list of nodes it is adjacent to. In this case the line:

    n1 n2

indicates node n1 is connected with a unidirectional link to n2. The following line indicates n2 is likewise connected to n1 with a unidirectional link. You can list more than one node, for example:

    n1 n2 n3 n4 n5

indicates n1 is connected to n2, n3, n4, and n5, each with a separate unidirectional link.

The next set of lines provides link configuration. By default, all links have a bandwidth of 1 Mbps, with a propagation delay of 1 ms, and infinite queue, and no random loss.

The line:

    n1 n2 10Mbps 10ms

changes the bandwidth of the link from n1 to n2 to be 10 Mbps and changes the propagation delay to 10 ms. The bandwidth can be expressed in terms of Gbps, Mbps, Kbps, or bps. The delay must be in ms. You can also configure queue size by using "100packets" and the loss with "0.1loss". The queue size must be in terms of packets and the loss rate is a floating point number between 0 and 1.

Any link parameters can be given in any order, so this is also valid:

    n1 n2 100packets 10ms 10Gbps

Lines starting with "#" are ignored.

# Syntax

Use the following syntax:

    net = Network('../networks/one-hop.txt')
