# nftables

What is it?

New Linux packet filtering framework
Looking to replace existing iptables framework.
Available in kernel ins V 3.13

One simplified userspace interface
Syntax v. different to iptables, v. similar to pf
Uses same hooks as iptables into kernel
No predefined tables and chains- makes for much lighter (and faster) system.
In reality linked to families- similar to iptables tables:
Ip
arp
ip6
bridge
inet
netdev

Hooks:
prerouting
input
forward
output
postrouting

Non-base chains do not see any packets
Each rule is assigned a unique handle number
Use handle number to manipulate (inc. delete) rules

New features:
Sets
Dictionaries
Intervals
Maps
Concatenations
Can only delete empty chain i.e. need to delete rules in it first

Under heavy development- moving target
Therefore always run as recent a kernel as possible.
iptables to nftables compatibility layer will convert syntax
