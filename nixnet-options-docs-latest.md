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



Name of the output binary\.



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
  <derivation bash-interactive-5.3p9>
  <derivation coreutils-9.11>
  <derivation gnused-4.9>
  <derivation iproute2-7.0.0>
  <derivation procps-4.0.6>
  <derivation util-linux-2.42>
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



## nodes\.\<name>\.networking\.interfaces\.\<name>\.netem



netem traffic shaping parameters\. Overrides veth-level netem\.



*Type:*
null or (submodule)



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.netem\.autoLimit



Compute queue limit from bandwidth-delay product\. Requires delayMs and rateMbit\. Defaults to false if not set on link or interface level\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.netem\.delayMs



One-way delay in milliseconds\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.netem\.limit



Queue size in packets\. Takes precedence over autoLimit\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.netem\.lossPercent



Packet loss percentage between 0 and 100 (e\.g\. 1 for 1%)\.



*Type:*
null or signed integer or floating point number



*Default:*

```nix
null
```



## nodes\.\<name>\.networking\.interfaces\.\<name>\.netem\.rateMbit



Rate limit in Mbit/s\.



*Type:*
null or signed integer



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
  <derivation bash-interactive-5.3p9>
  <derivation coreutils-9.11>
  <derivation gnused-4.9>
  <derivation iproute2-7.0.0>
  <derivation procps-4.0.6>
  <derivation util-linux-2.42>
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


