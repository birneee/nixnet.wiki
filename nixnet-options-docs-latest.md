# NixNet Options

## arp

Global default ARP setting for all interfaces\.



*Type:*
boolean



*Default:*

```nix
true
```



## arpPrefill



Global default arpPrefill setting for all interfaces\.



*Type:*
boolean



*Default:*

```nix
false
```



## bridges



Bridges to create\. Each bridge gets its own node of the same name\.



*Type:*
list of string



*Default:*

```nix
[ ]
```



## deterministicMacAddress



Global default deterministicMacAddress setting for all interfaces\. When enabled, MAC addresses are computed during nix evaluation (from node and interface name) instead of being assigned randomly by the kernel at runtime, so arpPrefill can embed them directly instead of reading them back at runtime\.



*Type:*
boolean



*Default:*

```nix
false
```



## ethtool



Global default ` ethtool ` settings (see ethtool(8)) for all interfaces\. Each field is overridden per-field by veth-level and then interface-level ethtool settings\. extraArgs is interface-level only\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## ethtool\.autoNegotiationFlowControl



Specifies whether pause autonegotiation should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.genericReceiveOffload



Specifies whether generic receive offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.genericSegmentationOffload



Specifies whether generic segmentation offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.largeReceiveOffload



Specifies whether large receive offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.nTupleFilter



Specifies whether Rx ntuple filters and actions should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.receiveChecksumOffload



Specifies whether RX checksumming should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.receiveHashingOffload



Specifies whether receive hashing offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.receiveVLANCTAGHardwareAcceleration



Specifies whether RX VLAN acceleration should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.rxBufferSize



Changes the number of ring entries for the Rx ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## ethtool\.rxCoalesceUsec



How long to wait, in microseconds, after an RX packet before triggering an interrupt (` ethtool -C <iface> rx-usecs <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## ethtool\.rxFlowControl



Specifies whether RX pause should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.rxJumboBufferSize



Changes the number of ring entries for the Rx Jumbo ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## ethtool\.rxMaxCoalescedFrames



Number of RX frames to wait for before triggering an interrupt (` ethtool -C <iface> rx-frames <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## ethtool\.rxMiniBufferSize



Changes the number of ring entries for the Rx Mini ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## ethtool\.scatterGather



Specifies whether scatter-gather should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.tcpSegmentationOffload



Specifies whether TCP segmentation offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.transmitChecksumOffload



Specifies whether TX checksumming should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.transmitVLANCTAGHardwareAcceleration



Specifies whether TX VLAN acceleration should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.txBufferSize



Changes the number of ring entries for the Tx ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## ethtool\.txCoalesceUsec



How long to wait, in microseconds, after a TX packet before triggering an interrupt (` ethtool -C <iface> tx-usecs <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## ethtool\.txFlowControl



Specifies whether TX pause should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.txMaxCoalescedFrames



Number of TX frames to wait for before triggering an interrupt (` ethtool -C <iface> tx-frames <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## ethtool\.udpFragmentationOffload



Specifies whether UDP fragmentation offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.useAdaptiveRxCoalesce



Whether the NIC should dynamically tune its RX interrupt coalescing based on traffic patterns (` ethtool -C <iface> adaptive-rx on|off `)\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## ethtool\.useAdaptiveTxCoalesce



Whether the NIC should dynamically tune its TX interrupt coalescing based on traffic patterns (` ethtool -C <iface> adaptive-tx on|off `)\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## link



Global default ` ip link set ` flags (see ip-link(8)) for all interfaces\. Each field is overridden per-field by veth-level and then interface-level link settings\. extraArgs is interface-level only\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## link\.alias



Interface alias/label (` ip link set dev <iface> alias <name> `)\.



*Type:*
null or string



*Default:*

```nix
null
```



## link\.allMulticast



Set/unset IFF_ALLMULTI: receive all multicast frames on the link, not just those it has joined a group for\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## link\.multicast



Set/unset IFF_MULTICAST (whether the interface is deemed multicast-capable)\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## link\.promiscuous



Set/unset IFF_PROMISC (promiscuous mode): receive all frames on the link, not just those addressed to this interface\. Needed by anything reading frames via a raw socket that aren’t addressed to its own MAC, e\.g\. a userspace L2 relay\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## link\.trailers



Set/unset trailer encapsulation\. Only meaningful for a handful of legacy link types (e\.g\. some ARPHRD_ETHER drivers); a no-op for veths\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## link\.transmitQueueLength



Transmit queue length (` ip link set dev <iface> txqueuelen <n> `)\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## mtu



MTU size for packets leaving the interface\. Leave empty to use the default\.
Same type as NixOS networking\.interfaces\.\<name>\.mtu\. Global default for all interfaces\. Can be overridden per veth via veths\.\*\.mtu or per interface via networking\.interfaces\.\<name>\.mtu\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



*Example:*

```nix
9000
```



## name



Name of the experiment, used as the derivation’s package name (e\.g\. its Nix store path prefix) and as a filename prefix for generated node/testbed script files\. The public entry point users run is always $out/bin/0-clear regardless of this value\.



*Type:*
string



*Default:*

```nix
"testbed"
```



## nodePackages



Packages prepended to PATH for all nodes\. Lower priority than node-level packages\. Defaults to a set of standard tools; extend with ` lib.mkOptionDefault [ yourPkg ] `\.



*Type:*
list of package



*Default:*

```nix
[
  <derivation busybox-mini>
  <derivation bash-5.3p9>
  <derivation coreutils-9.11>
  <derivation iproute2-7.0.0>
  <derivation util-linux-minimal-2.42>
]
```



## nodes



Network nodes (namespaces) to create\.



*Type:*
attribute set of (submodule)



*Default:*

```nix
{ }
```



## nodes\.\<name>\.packages



Packages prepended to PATH for all scripts in this node namespace\. Takes precedence over nodePackages\.



*Type:*
list of package



*Default:*

```nix
[ ]
```



## nodes\.\<name>\.layer2Transparent



Do not terminate a broadcast domain at this node: the veths on all of
its interfaces are treated as one domain that continues through it,
exactly as ` bridges ` does\. Effects:

 - arpPrefill resolves the true remote endpoints reachable through this
   node, and embeds their real MAC addresses, instead of stopping at
   this node’s own interface MACs
 - this node’s own interfaces are not addressable members of that
   domain and get no arpPrefill entries
 - unlike ` bridges `, no kernel bridge device is created and no
   interface is attached via ` master `; nixnet sets up no forwarding at
   all

Set it on a node that passes Ethernet frames between all of its
interfaces itself, outside the kernel — e\.g\. a userspace raw-socket
relay like PhantomLink\. It only describes what the node already does,
so do not set it on a node that forwards between just some of its
interfaces, or that rewrites MAC addresses in transit\.



*Type:*
boolean



*Default:*

```nix
false
```



## nodes\.\<name>\.networking



Network interface configuration\. Compatible with NixOS networking\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## nodes\.\<name>\.networking\.defaultGateway



The default gateway\. It can be left empty if it is auto-detected through DHCP\.
It can be specified as a string or an option set along with a network interface\.



*Type:*
null or (submodule)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.defaultGateway\.address



The default gateway address\.



*Type:*
string



## nodes\.\<name>\.networking\.defaultGateway\.interface



The default gateway interface\.



*Type:*
null or string



*Default:*

```nix
null
```



*Example:*

```nix
"enp0s3"
```



## nodes\.\<name>\.networking\.defaultGateway\.metric



The default gateway metric/preference\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



*Example:*

```nix
42
```



## nodes\.\<name>\.networking\.defaultGateway\.source



The default source address\.



*Type:*
null or string



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.defaultGateway6



The default ipv6 gateway\. It can be left empty if it is auto-detected through DHCP\.
It can be specified as a string or an option set along with a network interface\.



*Type:*
null or (submodule)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.defaultGateway6\.address



The default gateway address\.



*Type:*
string



## nodes\.\<name>\.networking\.defaultGateway6\.interface



The default gateway interface\.



*Type:*
null or string



*Default:*

```nix
null
```



*Example:*

```nix
"enp0s3"
```



## nodes\.\<name>\.networking\.defaultGateway6\.metric



The default gateway metric/preference\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



*Example:*

```nix
42
```



## nodes\.\<name>\.networking\.defaultGateway6\.source



The default source address\.



*Type:*
null or string



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces



The configuration for each network interface\.

Please note that ` systemd.network.netdevs ` has more features
and is better maintained\. When building new things, it is advised to
use that instead\.



*Type:*
attribute set of (submodule)



*Default:*

```nix
{ }
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.arp



Enable ARP on this interface\. Overrides veth-level and top-level arp\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.arpPrefill



Prefill ARP table with the peer’s MAC address\. Overrides veth-level and top-level arpPrefill\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.deterministicMacAddress



Compute this interface’s MAC address deterministically during nix evaluation instead of leaving it to the kernel at runtime\. Overrides veth-level and top-level deterministicMacAddress\. Ignored if macAddress is set explicitly\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool



Direct mappings of ` ethtool ` settings (see ethtool(8)) for this interface\. Each field overrides veth-level and top-level ethtool settings individually\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.autoNegotiationFlowControl



Specifies whether pause autonegotiation should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.extraArgs



Extra arguments run as a plain ` ethtool <iface> ... ` invocation
(ethtool’s default “change settings” mode, e\.g\.
` [ "speed" "1000" "duplex" "full" "autoneg" "off" ] `), for
ethtool(8) settings not otherwise modeled\. Interface-level only —
not available on ` veths.<name>.ethtool ` or the top-level ` ethtool `
option\.



*Type:*
null or (list of string)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.genericReceiveOffload



Specifies whether generic receive offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.genericSegmentationOffload



Specifies whether generic segmentation offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.largeReceiveOffload



Specifies whether large receive offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.nTupleFilter



Specifies whether Rx ntuple filters and actions should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.receiveChecksumOffload



Specifies whether RX checksumming should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.receiveHashingOffload



Specifies whether receive hashing offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.receiveVLANCTAGHardwareAcceleration



Specifies whether RX VLAN acceleration should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.rxBufferSize



Changes the number of ring entries for the Rx ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.rxCoalesceUsec



How long to wait, in microseconds, after an RX packet before triggering an interrupt (` ethtool -C <iface> rx-usecs <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.rxFlowControl



Specifies whether RX pause should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.rxJumboBufferSize



Changes the number of ring entries for the Rx Jumbo ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.rxMaxCoalescedFrames



Number of RX frames to wait for before triggering an interrupt (` ethtool -C <iface> rx-frames <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.rxMiniBufferSize



Changes the number of ring entries for the Rx Mini ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.scatterGather



Specifies whether scatter-gather should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.tcpSegmentationOffload



Specifies whether TCP segmentation offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.transmitChecksumOffload



Specifies whether TX checksumming should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.transmitVLANCTAGHardwareAcceleration



Specifies whether TX VLAN acceleration should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.txBufferSize



Changes the number of ring entries for the Tx ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.txCoalesceUsec



How long to wait, in microseconds, after a TX packet before triggering an interrupt (` ethtool -C <iface> tx-usecs <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.txFlowControl



Specifies whether TX pause should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.txMaxCoalescedFrames



Number of TX frames to wait for before triggering an interrupt (` ethtool -C <iface> tx-frames <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.udpFragmentationOffload



Specifies whether UDP fragmentation offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.useAdaptiveRxCoalesce



Whether the NIC should dynamically tune its RX interrupt coalescing based on traffic patterns (` ethtool -C <iface> adaptive-rx on|off `)\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ethtool\.useAdaptiveTxCoalesce



Whether the NIC should dynamically tune its TX interrupt coalescing based on traffic patterns (` ethtool -C <iface> adaptive-tx on|off `)\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.addresses



List of IPv4 addresses that will be statically assigned to the interface\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.addresses\.\*\.address



IPv4 address of the interface\. Leave empty to configure the
interface using DHCP\.



*Type:*
string



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.addresses\.\*\.prefixLength



Subnet mask of the interface, specified as the number of
bits in the prefix (` 24 `)\.



*Type:*
integer between 0 and 32 (both inclusive)



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes



List of extra IPv4 static routes that will be assigned to the interface\.

**Warning:** If the route type is the default ` unicast `, then the scope
is set differently depending on the value of ` networking.useNetworkd `:
the script-based backend sets it to ` link `, while networkd sets
it to ` global `\.

If you want consistency between the two implementations,
set the scope of the route manually with
` networking.interfaces.eth0.ipv4.routes = [{ options.scope = "global"; }] `
for example\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.address



IPv4 address of the network\.



*Type:*
string



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.options



Other route options\. See the symbol ` OPTIONS `
in the ` ip-route(8) ` manual page for the details\.
You may also specify ` metric `,
` src `, ` protocol `,
` scope `, ` from `
and ` table `, which are technically
not route options, in the sense used in the manual\.



*Type:*
attribute set of string



*Default:*

```nix
{ }
```



*Example:*

```nix
{
  mtu = "1492";
  window = "524288";
}
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.prefixLength



Subnet mask of the network, specified as the number of
bits in the prefix (` 24 `)\.



*Type:*
integer between 0 and 32 (both inclusive)



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.type



Type of the route\.  See the ` Route types ` section
in the ` ip-route(8) ` manual page for the details\.

Note that ` prohibit `, ` blackhole `,
` unreachable `, and ` throw ` cannot
be configured per device, so they are not available here\. Similarly,
` nat ` hasn’t been supported since kernel 2\.6\.



*Type:*
null or one of “unicast”, “local”, “broadcast”, “multicast”



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.via



IPv4 address of the next hop\.



*Type:*
null or string



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.addresses



List of IPv6 addresses that will be statically assigned to the interface\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.addresses\.\*\.address



IPv6 address of the interface\. Leave empty to configure the
interface using DHCP\.



*Type:*
string



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.addresses\.\*\.prefixLength



Subnet mask of the interface, specified as the number of
bits in the prefix (` 64 `)\.



*Type:*
integer between 0 and 128 (both inclusive)



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes



List of extra IPv6 static routes that will be assigned to the interface\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.address



IPv6 address of the network\.



*Type:*
string



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.options



Other route options\. See the symbol ` OPTIONS `
in the ` ip-route(8) ` manual page for the details\.
You may also specify ` metric `,
` src `, ` protocol `,
` scope `, ` from `
and ` table `, which are technically
not route options, in the sense used in the manual\.



*Type:*
attribute set of string



*Default:*

```nix
{ }
```



*Example:*

```nix
{
  mtu = "1492";
  window = "524288";
}
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.prefixLength



Subnet mask of the network, specified as the number of
bits in the prefix (` 64 `)\.



*Type:*
integer between 0 and 128 (both inclusive)



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.type

Type of the route\.  See the ` Route types ` section
in the ` ip-route(8) ` manual page for the details\.

Note that ` prohibit `, ` blackhole `,
` unreachable `, and ` throw ` cannot
be configured per device, so they are not available here\. Similarly,
` nat ` hasn’t been supported since kernel 2\.6\.



*Type:*
null or one of “unicast”, “local”, “broadcast”, “multicast”



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.via



IPv6 address of the next hop\.



*Type:*
null or string



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.link



Direct mappings of ` ip link set ` flags (see ip-link(8)) for this interface\. Each field overrides veth-level and top-level link settings individually\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.link\.alias



Interface alias/label (` ip link set dev <iface> alias <name> `)\.



*Type:*
null or string



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.link\.allMulticast



Set/unset IFF_ALLMULTI: receive all multicast frames on the link, not just those it has joined a group for\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.link\.extraArgs



Extra arguments appended verbatim to this interface’s
` ip link set dev <iface> ... ` invocation, e\.g\.
` [ "group" "100" ] ` or ` [ "gso_max_size" "65536" ] `\. Escape hatch for
ip-link(8) settings not otherwise modeled\. Interface-level only —
not available on ` veths.<name>.link ` or the top-level ` link ` option\.



*Type:*
null or (list of string)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.link\.multicast



Set/unset IFF_MULTICAST (whether the interface is deemed multicast-capable)\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.link\.promiscuous



Set/unset IFF_PROMISC (promiscuous mode): receive all frames on the link, not just those addressed to this interface\. Needed by anything reading frames via a raw socket that aren’t addressed to its own MAC, e\.g\. a userspace L2 relay\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.link\.trailers



Set/unset trailer encapsulation\. Only meaningful for a handful of legacy link types (e\.g\. some ARPHRD_ETHER drivers); a no-op for veths\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.link\.transmitQueueLength



Transmit queue length (` ip link set dev <iface> txqueuelen <n> `)\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.macAddress



MAC address of the interface\. Leave empty to use the default\.
Same type as NixOS networking\.interfaces\.\<name>\.macAddress\. Known at nix-eval time, so arpPrefill uses it directly instead of reading it back at runtime\. Takes precedence over deterministicMacAddress\.



*Type:*
null or string



*Default:*

```nix
null
```



*Example:*

```nix
"00:11:22:33:44:55"
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.mtu



MTU size for packets leaving the interface\. Leave empty to use the default\.
Same type as NixOS networking\.interfaces\.\<name>\.mtu\. Overrides veth-level and top-level mtu\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



*Example:*

```nix
9000
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs



Qdiscs by name, chained via parent, merged over the veth-level qdisc of the same name:
fields of the same kind are inherited, another kind replaces it, null removes it\.



*Type:*
attribute set of (null or (submodule))



*Default:*

```nix
{ }
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem



Network emulator qdisc (delay, loss, rate), see tc-netem(8)\. Acts on whole GSO packets of up to 64 KB, a tbf parent splits them into their segments\. Exactly one kind per qdisc\.



*Type:*
null or (submodule)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.delayMs



One-way delay in milliseconds\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.ecn



Mark packets with Explicit Congestion Notification instead of dropping them (` ecn `)\. tc requires a loss model\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.extraArgs



Extra arguments appended verbatim to the ` tc qdisc ... netem ` invocation, e\.g\.
` [ "delay" "10ms" "2ms" "distribution" "normal" ] ` or ` [ "duplicate" "1%" ] `\.
Escape hatch for tc-netem(8) parameters not otherwise modeled, which must not
repeat a modeled one\.



*Type:*
null or (list of string)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.extraLimitPackets



Queue size in packets on top of the bandwidth-delay product, i\.e\. the buffer of the
emulated bottleneck\. With 0 the queue just holds the packets in flight, with more
they queue up as in a router buffer\. Requires delayMs and rateMbit\. The
bandwidth-delay product is counted in packets of the interface’s mtu, smaller
packets fill the queue earlier, GSO packets later\. Exclusive with limitPackets\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.limitPackets



Queue size in packets (` limit `), counting delayed packets too, regardless of their
size, so a GSO packet counts as one\. Exclusive with extraLimitPackets\.



*Type:*
null or (positive integer, meaning >0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss



Packet loss model, exactly one of ` random `, ` state ` or ` gemodel `, mirroring
` tc qdisc ... netem loss `\. All parameters are percentages between 0 and 100\.
See tc-netem(8)\.



*Type:*
null or attribute-tagged union with choices: gemodel, random, state



*Default:*

```nix
null
```



*Example:*

```nix
{ gemodel = { p = 1; r = 10; }; }
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel



Gilbert-Elliott burst loss model, ` loss gemodel PERCENT [ R [ 1-H [ 1-K ] ] ] `\.
A good and a bad state, each with its own loss probability\. As with tc, an optional
parameter requires all before it, unset ones default to r = 100 - p, 1-H = 100 and
1-K = 0\. With only p set this reduces to random loss of p percent, setting r gives
the Simple Gilbert model: every packet in the bad state is lost, none in the good state\.



*Type:*
submodule



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel\.oneMinusH



1-H, the loss probability in the bad state\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel\.oneMinusK



1-K, the loss probability in the good state\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel\.p



PERCENT (shown as p by ` tc qdisc show `), the per-packet probability of moving
from the good to the bad state\. Not, as tc-netem(8) puts it, the probability
of starting in the bad state\.



*Type:*
integer or floating point number between 0 and 100 (both inclusive)



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel\.r



R, the per-packet probability of moving from the bad to the good state\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.random



Independent random loss, ` loss random PERCENT [ CORRELATION ] `\.
The legacy form ` loss PERCENT ` is the same model\.



*Type:*
submodule



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.random\.correlation



CORRELATION in percent, how much the previous random value biases the next one\.
Only approximates burst losses, prefer ` state ` or ` gemodel ` for that\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.random\.percent



PERCENT, the probability in percent that a packet is lost\.



*Type:*
integer or floating point number between 0 and 100 (both inclusive)



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state



4-state Markov chain, ` loss state P13 [ P31 [ P32 [ P23 [ P14 ] ] ] ] `\.
The states are 1 packet received within a gap, 2 packet received within a burst,
3 packet lost within a burst and 4 isolated packet loss within a gap\.
pXY is the per-packet probability in percent of moving from state X to state Y\.
As with tc, an optional parameter requires all before it, unset ones default to
p31 = 100 - p13, p32 = 0, p23 = 100 and p14 = 0\.



*Type:*
submodule



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p13



P13, from 1 (received in gap) to 3 (lost in burst): a loss burst starts\.



*Type:*
integer or floating point number between 0 and 100 (both inclusive)



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p14



P14, from 1 (received in gap) to 4 (isolated loss)\. State 4 always returns to 1\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p23



P23, from 2 (received in burst) to 3 (lost in burst)\. State 2 has no other exit, so 0 makes it absorbing\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p31



P31, from 3 (lost in burst) to 1 (received in gap): the burst ends\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p32



P32, from 3 (lost in burst) to 2 (received in burst)\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.netem\.rateMbit



Rate limit in Mbit/s, fractions allowed (e\.g\. 0\.5)\.



*Type:*
null or (positive integer or floating point number, meaning >0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.parent



Name of the parent qdisc, of which this is the only child\. Unset or “root” for the
root qdisc, “root” also overriding an inherited parent\.



*Type:*
null or string



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.tbf



Token bucket filter qdisc, see tc-tbf(8)\. Exactly one kind per qdisc\.



*Type:*
null or (submodule)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.tbf\.burstBytes



Bucket size in bytes (` burst `), as rounded by tc also the largest packet tbf passes on:
larger GSO packets are split into their segments, other larger packets are dropped\.
At least the largest frame (the interface’s mtu + 14), smaller than a GSO packet
to split it\. Required\.



*Type:*
null or (positive integer, meaning >0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.tbf\.extraArgs



Extra arguments appended verbatim to the ` tc qdisc ... tbf ` invocation, for tc-tbf(8) parameters not otherwise modeled\.



*Type:*
null or (list of string)



*Default:*

```nix
null
```



*Example:*

```nix
[
  "peakrate"
  "1gbit"
  "mtu"
  "1514"
]
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.tbf\.latencyMs



Maximum time a packet may wait in the queue (` latency `)\. Exactly one of limitBytes and latencyMs\.



*Type:*
null or (positive integer or floating point number, meaning >0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.tbf\.limitBytes



Queue size in bytes (` limit `)\. Exactly one of limitBytes and latencyMs\.



*Type:*
null or (positive integer, meaning >0)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.qdiscs\.\<name>\.tbf\.rateMbit



Token rate in Mbit/s (` rate `), fractions allowed (e\.g\. 0\.5)\. Required\.



*Type:*
null or (positive integer or floating point number, meaning >0)



*Default:*

```nix
null
```



## nodes\.\<name>\.postSetup



Shell code to run inside this node namespace before testbed postSetup\.



*Type:*
string



*Default:*

```nix
""
```



## nodes\.\<name>\.preSetup



Shell code to run inside this node namespace after it is created\. Runs after testbed preSetup\.



*Type:*
string



*Default:*

```nix
""
```



## nodes\.\<name>\.scripts



Scripts to run in this node\. The attribute key is used as the script filename\. Background scripts are launched in parallel; foreground scripts run sequentially after all background scripts are started\.



*Type:*
(list of anything) or attribute set of (submodule)



*Default:*

```nix
{ }
```



## nodes\.\<name>\.scripts\.\<name>\.await



Wait for this script to finish before stopping the testbed\. Only applies to background scripts\.



*Type:*
boolean



*Default:*

```nix
false
```



## nodes\.\<name>\.scripts\.\<name>\.exec



Script to run in this node\. May be multi-line\.



*Type:*
string



*Example:*

```nix
'''
  ${pkgs.curl}/bin/curl https://example.com
  cat ${nixnet.hostBind "/etc/os-release"}
'''

```



## nodes\.\<name>\.scripts\.\<name>\.foreground



Run this script in the foreground without output redirection\. Runs after all background scripts are started\. Use for interactive shells or tools that require a terminal\.



*Type:*
boolean



*Default:*

```nix
false
```



## nodes\.\<name>\.sharePipeWire



Bind the PipeWire and PulseAudio-compat sockets into the sandbox, enabling audio output\.



*Type:*
boolean



*Default:*

```nix
false
```



## nodes\.\<name>\.shareWayland



Bind the Wayland display socket and graphics devices into the sandbox, enabling GUI applications\.



*Type:*
boolean



*Default:*

```nix
false
```



## nodes\.\<name>\.sysctl



Runtime parameters of the Linux kernel, as set by
` sysctl(8) `\.  Note that sysctl
parameters names must be enclosed in quotes
(e\.g\. ` "vm.swappiness" ` instead of
` vm.swappiness `)\.  The value of each
parameter may be a string, integer, boolean, or null
(signifying the option will not appear at all)\.



*Type:*
open submodule of attribute set of (sysctl option value)



*Default:*

```nix
{ }
```



*Example:*

```nix
{ "net.ipv4.tcp_syncookies" = false; "vm.swappiness" = 60; }

```



## nodes\.\<name>\.sysctl\."net\.core\.rmem_max"



The maximum receive socket buffer size in bytes\. In case of conflicting values, the highest will be used\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/3a2vdn5i7vd2wl654xs8nb52jf1v6cbh-source/nixos/modules/config/sysctl\.nix](file:///nix/store/3a2vdn5i7vd2wl654xs8nb52jf1v6cbh-source/nixos/modules/config/sysctl.nix)



## nodes\.\<name>\.sysctl\."net\.core\.wmem_max"



The maximum send socket buffer size in bytes\. In case of conflicting values, the highest will be used\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/3a2vdn5i7vd2wl654xs8nb52jf1v6cbh-source/nixos/modules/config/sysctl\.nix](file:///nix/store/3a2vdn5i7vd2wl654xs8nb52jf1v6cbh-source/nixos/modules/config/sysctl.nix)



## nodes\.\<name>\.workDir



Working directory for this node\. Relative to the testbed workDir if not absolute\. ` {node} ` is replaced with the node name\.



*Type:*
null or string



*Default:*

```nix
"{node}"
```



## postRun



Shell code to run after the run phase (after all awaited scripts have exited)\. Runs as root\.



*Type:*
string



*Default:*

```nix
""
```



## postSetup



Shell code to run after the setup phase (after nodes, links, and routes are configured)\. Runs as root\.



*Type:*
string



*Default:*

```nix
""
```



## preRun



Shell code to run before the run phase (before scripts are launched)\. Runs as root\.



*Type:*
string



*Default:*

```nix
""
```



## preSetup



Shell code to run before the setup phase (before nodes and links are created)\. Runs as root\.



*Type:*
string



*Default:*

```nix
""
```



## scripts



Scripts to run in the testbed context (outside any node)\. Background scripts are launched in parallel with node scripts; foreground scripts run sequentially after all background scripts are started\. The attribute key is used as the script filename\.



*Type:*
(list of anything) or attribute set of (submodule)



*Default:*

```nix
{ }
```



## scripts\.\<name>\.await



Wait for this script to finish before stopping the testbed\. Only applies to background scripts\.



*Type:*
boolean



*Default:*

```nix
false
```



## scripts\.\<name>\.exec



Script to run in the testbed context (outside any node)\. May be multi-line\.



*Type:*
string



*Example:*

```nix
'''
  ${pkgs.curl}/bin/curl https://example.com
  cat ${nixnet.hostBind "/etc/os-release"}
'''

```



## scripts\.\<name>\.foreground



Run this script in the foreground without output redirection\. Runs after all background scripts are started\. Use for interactive shells or tools that require a terminal\.



*Type:*
boolean



*Default:*

```nix
false
```



## sharePipeWire



Bind the PipeWire and PulseAudio-compat sockets into the sandbox, enabling audio output\.



*Type:*
boolean



*Default:*

```nix
false
```



## shareWayland



Bind the Wayland display socket and graphics devices into the sandbox, enabling GUI applications\.



*Type:*
boolean



*Default:*

```nix
false
```



## sysctl



Runtime parameters of the Linux kernel, as set by
` sysctl(8) `\.  Note that sysctl
parameters names must be enclosed in quotes
(e\.g\. ` "vm.swappiness" ` instead of
` vm.swappiness `)\.  The value of each
parameter may be a string, integer, boolean, or null
(signifying the option will not appear at all)\.
Can be overridden per node\.



*Type:*
open submodule of attribute set of (sysctl option value)



*Default:*

```nix
{ }
```



*Example:*

```nix
{ "net.ipv4.tcp_syncookies" = false; "vm.swappiness" = 60; }

```



## sysctl\."net\.core\.rmem_max"



The maximum receive socket buffer size in bytes\. In case of conflicting values, the highest will be used\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/3a2vdn5i7vd2wl654xs8nb52jf1v6cbh-source/nixos/modules/config/sysctl\.nix](file:///nix/store/3a2vdn5i7vd2wl654xs8nb52jf1v6cbh-source/nixos/modules/config/sysctl.nix)



## sysctl\."net\.core\.wmem_max"



The maximum send socket buffer size in bytes\. In case of conflicting values, the highest will be used\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/3a2vdn5i7vd2wl654xs8nb52jf1v6cbh-source/nixos/modules/config/sysctl\.nix](file:///nix/store/3a2vdn5i7vd2wl654xs8nb52jf1v6cbh-source/nixos/modules/config/sysctl.nix)



## testbedPackages



Packages prepended to PATH for testbed hooks (preSetup, postSetup, preRun, postRun) and testbed-level scripts\. Defaults to a set of standard tools; extend with ` lib.mkOptionDefault [ yourPkg ] `\.



*Type:*
list of package



*Default:*

```nix
[
  <derivation busybox-mini>
  <derivation bash-5.3p9>
  <derivation coreutils-9.11>
  <derivation iproute2-7.0.0>
  <derivation util-linux-minimal-2.42>
  <derivation ethtool-7.0>
]
```



## veths



veth pairs to create between nodes\. The attribute key is used as the default interface name\.



*Type:*
(list of anything) or attribute set of (submodule)



*Default:*

```nix
{ }
```



## veths\.\<name>\.a



First endpoint of this veth pair\.



*Type:*
submodule



## veths\.\<name>\.a\.iface



Interface name within the node\.



*Type:*
string



## veths\.\<name>\.a\.node



Node or bridge for this endpoint\.



*Type:*
string



## veths\.\<name>\.arp



Enable ARP for both endpoints of this veth pair\. Overrides top-level arp\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.arpPrefill



Prefill ARP table for both endpoints of this veth pair\. Overrides top-level arpPrefill\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.b



Second endpoint of this veth pair\.



*Type:*
submodule



## veths\.\<name>\.b\.iface



Interface name within the node\.



*Type:*
string



## veths\.\<name>\.b\.node



Node or bridge for this endpoint\.



*Type:*
string



## veths\.\<name>\.deterministicMacAddress



Compute both endpoints’ MAC addresses deterministically during nix evaluation instead of leaving it to the kernel at runtime\. Overrides top-level deterministicMacAddress\. Ignored for an endpoint whose interface sets macAddress explicitly\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool



Direct mappings of ` ethtool ` settings (see ethtool(8)) for both endpoints of this veth pair\. Each field overrides top-level ethtool settings individually; overridden per-field by the interface-level ethtool option\. extraArgs is interface-level only\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## veths\.\<name>\.ethtool\.autoNegotiationFlowControl



Specifies whether pause autonegotiation should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.genericReceiveOffload



Specifies whether generic receive offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.genericSegmentationOffload



Specifies whether generic segmentation offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.largeReceiveOffload



Specifies whether large receive offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.nTupleFilter



Specifies whether Rx ntuple filters and actions should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.receiveChecksumOffload



Specifies whether RX checksumming should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.receiveHashingOffload



Specifies whether receive hashing offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.receiveVLANCTAGHardwareAcceleration



Specifies whether RX VLAN acceleration should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.rxBufferSize



Changes the number of ring entries for the Rx ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.rxCoalesceUsec



How long to wait, in microseconds, after an RX packet before triggering an interrupt (` ethtool -C <iface> rx-usecs <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.rxFlowControl



Specifies whether RX pause should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.rxJumboBufferSize



Changes the number of ring entries for the Rx Jumbo ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.rxMaxCoalescedFrames



Number of RX frames to wait for before triggering an interrupt (` ethtool -C <iface> rx-frames <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.rxMiniBufferSize



Changes the number of ring entries for the Rx Mini ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.scatterGather



Specifies whether scatter-gather should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.tcpSegmentationOffload



Specifies whether TCP segmentation offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.transmitChecksumOffload



Specifies whether TX checksumming should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.transmitVLANCTAGHardwareAcceleration



Specifies whether TX VLAN acceleration should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.txBufferSize



Changes the number of ring entries for the Tx ring\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.txCoalesceUsec



How long to wait, in microseconds, after a TX packet before triggering an interrupt (` ethtool -C <iface> tx-usecs <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.txFlowControl

Specifies whether TX pause should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.txMaxCoalescedFrames



Number of TX frames to wait for before triggering an interrupt (` ethtool -C <iface> tx-frames <n> `)\. Trades latency for fewer interrupts\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.udpFragmentationOffload



Specifies whether UDP fragmentation offload should be enabled\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.useAdaptiveRxCoalesce



Whether the NIC should dynamically tune its RX interrupt coalescing based on traffic patterns (` ethtool -C <iface> adaptive-rx on|off `)\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.ethtool\.useAdaptiveTxCoalesce



Whether the NIC should dynamically tune its TX interrupt coalescing based on traffic patterns (` ethtool -C <iface> adaptive-tx on|off `)\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.link



Direct mappings of ` ip link set ` flags (see ip-link(8)) for both endpoints of this veth pair\. Each field overrides top-level link settings individually; overridden per-field by the interface-level link option\. extraArgs is interface-level only\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## veths\.\<name>\.link\.alias



Interface alias/label (` ip link set dev <iface> alias <name> `)\.



*Type:*
null or string



*Default:*

```nix
null
```



## veths\.\<name>\.link\.allMulticast



Set/unset IFF_ALLMULTI: receive all multicast frames on the link, not just those it has joined a group for\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.link\.multicast



Set/unset IFF_MULTICAST (whether the interface is deemed multicast-capable)\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.link\.promiscuous



Set/unset IFF_PROMISC (promiscuous mode): receive all frames on the link, not just those addressed to this interface\. Needed by anything reading frames via a raw socket that aren’t addressed to its own MAC, e\.g\. a userspace L2 relay\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.link\.trailers



Set/unset trailer encapsulation\. Only meaningful for a handful of legacy link types (e\.g\. some ARPHRD_ETHER drivers); a no-op for veths\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.link\.transmitQueueLength



Transmit queue length (` ip link set dev <iface> txqueuelen <n> `)\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.mtu



MTU size for packets leaving the interface\. Leave empty to use the default\.
Same type as NixOS networking\.interfaces\.\<name>\.mtu\. Overrides top-level mtu\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



*Example:*

```nix
9000
```



## veths\.\<name>\.qdiscs



Qdiscs applied to both endpoints by name, chained via parent\. Overridden per interface and name via networking\.interfaces\.



*Type:*
attribute set of (null or (submodule))



*Default:*

```nix
{ }
```



*Example:*

```nix
{
  shaper.tbf = { rateMbit = 100; burstBytes = 1514; limitBytes = 1000000; };
  emulator = {
    parent = "shaper";
    netem = { delayMs = 10; loss.random.percent = 0.5; };
  };
}

```



## veths\.\<name>\.qdiscs\.\<name>\.netem



Network emulator qdisc (delay, loss, rate), see tc-netem(8)\. Acts on whole GSO packets of up to 64 KB, a tbf parent splits them into their segments\. Exactly one kind per qdisc\.



*Type:*
null or (submodule)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.delayMs



One-way delay in milliseconds\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.ecn



Mark packets with Explicit Congestion Notification instead of dropping them (` ecn `)\. tc requires a loss model\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.extraArgs



Extra arguments appended verbatim to the ` tc qdisc ... netem ` invocation, e\.g\.
` [ "delay" "10ms" "2ms" "distribution" "normal" ] ` or ` [ "duplicate" "1%" ] `\.
Escape hatch for tc-netem(8) parameters not otherwise modeled, which must not
repeat a modeled one\.



*Type:*
null or (list of string)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.extraLimitPackets



Queue size in packets on top of the bandwidth-delay product, i\.e\. the buffer of the
emulated bottleneck\. With 0 the queue just holds the packets in flight, with more
they queue up as in a router buffer\. Requires delayMs and rateMbit\. The
bandwidth-delay product is counted in packets of the interface’s mtu, smaller
packets fill the queue earlier, GSO packets later\. Exclusive with limitPackets\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.limitPackets



Queue size in packets (` limit `), counting delayed packets too, regardless of their
size, so a GSO packet counts as one\. Exclusive with extraLimitPackets\.



*Type:*
null or (positive integer, meaning >0)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss



Packet loss model, exactly one of ` random `, ` state ` or ` gemodel `, mirroring
` tc qdisc ... netem loss `\. All parameters are percentages between 0 and 100\.
See tc-netem(8)\.



*Type:*
null or attribute-tagged union with choices: gemodel, random, state



*Default:*

```nix
null
```



*Example:*

```nix
{ gemodel = { p = 1; r = 10; }; }
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel



Gilbert-Elliott burst loss model, ` loss gemodel PERCENT [ R [ 1-H [ 1-K ] ] ] `\.
A good and a bad state, each with its own loss probability\. As with tc, an optional
parameter requires all before it, unset ones default to r = 100 - p, 1-H = 100 and
1-K = 0\. With only p set this reduces to random loss of p percent, setting r gives
the Simple Gilbert model: every packet in the bad state is lost, none in the good state\.



*Type:*
submodule



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel\.oneMinusH



1-H, the loss probability in the bad state\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel\.oneMinusK



1-K, the loss probability in the good state\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel\.p



PERCENT (shown as p by ` tc qdisc show `), the per-packet probability of moving
from the good to the bad state\. Not, as tc-netem(8) puts it, the probability
of starting in the bad state\.



*Type:*
integer or floating point number between 0 and 100 (both inclusive)



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.gemodel\.r



R, the per-packet probability of moving from the bad to the good state\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.random



Independent random loss, ` loss random PERCENT [ CORRELATION ] `\.
The legacy form ` loss PERCENT ` is the same model\.



*Type:*
submodule



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.random\.correlation



CORRELATION in percent, how much the previous random value biases the next one\.
Only approximates burst losses, prefer ` state ` or ` gemodel ` for that\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.random\.percent



PERCENT, the probability in percent that a packet is lost\.



*Type:*
integer or floating point number between 0 and 100 (both inclusive)



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state



4-state Markov chain, ` loss state P13 [ P31 [ P32 [ P23 [ P14 ] ] ] ] `\.
The states are 1 packet received within a gap, 2 packet received within a burst,
3 packet lost within a burst and 4 isolated packet loss within a gap\.
pXY is the per-packet probability in percent of moving from state X to state Y\.
As with tc, an optional parameter requires all before it, unset ones default to
p31 = 100 - p13, p32 = 0, p23 = 100 and p14 = 0\.



*Type:*
submodule



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p13



P13, from 1 (received in gap) to 3 (lost in burst): a loss burst starts\.



*Type:*
integer or floating point number between 0 and 100 (both inclusive)



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p14



P14, from 1 (received in gap) to 4 (isolated loss)\. State 4 always returns to 1\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p23



P23, from 2 (received in burst) to 3 (lost in burst)\. State 2 has no other exit, so 0 makes it absorbing\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p31



P31, from 3 (lost in burst) to 1 (received in gap): the burst ends\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.loss\.state\.p32



P32, from 3 (lost in burst) to 2 (received in burst)\.



*Type:*
null or integer or floating point number between 0 and 100 (both inclusive)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.netem\.rateMbit



Rate limit in Mbit/s, fractions allowed (e\.g\. 0\.5)\.



*Type:*
null or (positive integer or floating point number, meaning >0)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.parent



Name of the parent qdisc, of which this is the only child\. Unset or “root” for the
root qdisc, “root” also overriding an inherited parent\.



*Type:*
null or string



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.tbf



Token bucket filter qdisc, see tc-tbf(8)\. Exactly one kind per qdisc\.



*Type:*
null or (submodule)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.tbf\.burstBytes



Bucket size in bytes (` burst `), as rounded by tc also the largest packet tbf passes on:
larger GSO packets are split into their segments, other larger packets are dropped\.
At least the largest frame (the interface’s mtu + 14), smaller than a GSO packet
to split it\. Required\.



*Type:*
null or (positive integer, meaning >0)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.tbf\.extraArgs



Extra arguments appended verbatim to the ` tc qdisc ... tbf ` invocation, for tc-tbf(8) parameters not otherwise modeled\.



*Type:*
null or (list of string)



*Default:*

```nix
null
```



*Example:*

```nix
[
  "peakrate"
  "1gbit"
  "mtu"
  "1514"
]
```



## veths\.\<name>\.qdiscs\.\<name>\.tbf\.latencyMs



Maximum time a packet may wait in the queue (` latency `)\. Exactly one of limitBytes and latencyMs\.



*Type:*
null or (positive integer or floating point number, meaning >0)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.tbf\.limitBytes



Queue size in bytes (` limit `)\. Exactly one of limitBytes and latencyMs\.



*Type:*
null or (positive integer, meaning >0)



*Default:*

```nix
null
```



## veths\.\<name>\.qdiscs\.\<name>\.tbf\.rateMbit



Token rate in Mbit/s (` rate `), fractions allowed (e\.g\. 0\.5)\. Required\.



*Type:*
null or (positive integer or floating point number, meaning >0)



*Default:*

```nix
null
```



## workDir



Working directory for the testbed\. Created if absent\. ` {run} ` is replaced at runtime with a two-digit zero-padded run index (default ` 00 `), e\.g\. with ` nix run . 5 ` uses ` out/05 `\. Pass a range to run multiple times: ` nix run . 1-5 `\.



*Type:*
null or string



*Default:*

```nix
"out/{run}"
```



## workDirEnsureEmpty



Abort if workDir exists and is not empty, preventing existing results from being overwritten\.



*Type:*
boolean



*Default:*

```nix
true
```


