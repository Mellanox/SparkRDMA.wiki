Infiniband networks are inherently lossless. They incorporate a link level flow control to ensure that packets are not dropped within the fabric. RoCE implements the Infiniband protocol over a standard Ethernet/IP network, which can be lossy. Due to the performance implications of a lossy network when running RoCE, it is recommended to enable flow control within your fabric.

For detailed information, please refer to [Network Considerations for Global Pause, PFC and QoS with Mellanox Switches and Adapters](https://community.mellanox.com/docs/DOC-2022) document.

## Flow Control (Global Pause) ##

The Ethernet standard (802.3) was designed as unreliable. There was no guarantee for packets to reach the required destinations as it was designed to be done in upper layer protocols (e.g. TCP).

Later on, the IEEE 802.3x (Annex 31B of 802.3) flow control standard was defined for applications that cannot build reliability on the upper layers protocols. It enables receiving buffer feedback (e.g. overflow) from a receiver to its sender.

The pause action (XOFF) is a control frame sent by the receiver to alert the sender that the receiver buffer is stressed and will potentially be overflowed. The sender responds by stopping transmission of any new packets until the receiver is ready to accept them again. The pause frame contains a timeout value. The sender will wait during this timeout or until XON control message is received.

### Configuring global pause for Mellanox adapters:
```
    ethtool -a <mlnx interface name>

    $ ethtool -a ens2
    Pause parameters for ens2:
    Autonegotiate:      off
    RX:         off
    TX:         off
```
If the RX and TX settings are turned off, then they should be enabled:
```
    $ ethtool -A ens2 rx on tx on

    $ ethtool -a ens2
    Pause parameters for ens2:
    Autonegotiate:      off
    RX:         on
    TX:         on
```
After enabling flow control on the adapters, it should also be done on the switch. When using Mellanox switches you can run the following commands on individual ports, or provide a range:
```
mellanox-switch [standalone: master] (config) # interface ethernet 1/1-1/32 flowcontrol receive on force
mellanox-switch [standalone: master] (config) # interface ethernet 1/1-1/32 flowcontrol send on force
```
If you are using a switch from another vendor, then you will need to refer to their documentation for enabling global pause (IEEE 802.3x port based flow control).

## Priority Flow Control (PFC) ##
IEEE 802.1Qbb PFC extends the basic IEEE 802.3x to multiple classes (8 classes). It enables applications that require flow control to coexist on the same link with applications that can manage without flow control. PFC defines each one of the eight different types of flows that can be subject to flow control. In case of L2 network, PFC uses the priority bits within the VLAN tag (IEEE 802.1p) to differentiate up to eight types of flows that can be subject to flow control (each one independently).

**Note:** PFC and Global pause flow control cannot be running together on the same interface, either one of them can be enabled.

## Quality of Service (QoS) ##
QoS is the ability to give different levels of service for different types of applications (e.g. higher service for more important traffic flows and lower service for less important application types).

QoS does not force the usage of PFC. There could be networks with multiple traffic classes that none of the traffic classes require no-drop (loss-less) characteristics.

When QoS is disabled in the network, only one ingress buffer can be used in the switches. When enabling QoS in the network, there is a must to use multiple buffers (one for each traffic class) for the ingress traffic to differentiate between the traffic flows.

In this example, when QoS is enabled, there are three traffic classes: TC1, TC2, and TC3. Each one has its own buffer. In case TC1 buffer is full (packets are being dropped or traffic is paused), it does not affect TC2 or TC3 buffers and QoS policy.

![qos](https://user-images.githubusercontent.com/1121987/46471155-bef38700-c7e1-11e8-9416-f2f0beef233c.png)

More information can be found on [Understanding QoS Configuration for RoCE](https://community.mellanox.com/docs/DOC-2894) document.

### Lossless fabric with L3(DSCP) configuration

Check the flow control settings for Mellanox network adapters by running the command: 
```
ethtool -a <mlnx interface name>
```
You shall get RX and TX set off. If the RX and TX settings are turned on, as shown below, then they should be disabled:
```
# ethtool -A enp1f0 rx off tx off 
# ethtool -a enp1f0 
Pause parameters for enp1f0:
Autonegotiate:      off 
RX:         off 
TX:         off
```
Follow the procedure in this post: [Lossless RoCE Configuration for Linux Drivers in DSCP-Based QoS Mode](https://community.mellanox.com/docs/DOC-2881). It provides a configuration example for Mellanox devices installed with MLNX_OFED running RoCE over a lossless network, in DSCP-based QoS mode.

For switch side please configure your switch accordingly with the [Lossless RoCE Configuration for MLNX-OS Switches in DSCP-Based QoS Mode](https://community.mellanox.com/docs/DOC-3017) document.