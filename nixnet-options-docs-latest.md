# NixNet Options

## packages



Packages prepended to PATH for testbed hooks (preSetup, postSetup, preRun, postRun)\. Not automatically available to scripts; set sharePath on a script to inherit these\.



*Type:*
list of package



*Default:*

```nix
[ ]
```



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



Bridges to create\. Each bridge gets its own network namespace of the same name\.



*Type:*
list of string



*Default:*

```nix
[ ]
```



## mtu



Global default MTU for all veth interfaces\. Can be overridden per interface via networking\.interfaces\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## name



Name of the output binary\.



*Type:*
string



*Default:*

```nix
"network-testbed"
```



## namespaces



Network namespaces to create\.



*Type:*
attribute set of (submodule)



*Default:*

```nix
{ }
```



## namespaces\.\<name>\.packages



Packages prepended to PATH for all scripts in this namespace\.



*Type:*
list of package



*Default:*

```nix
[ ]
```



## namespaces\.\<name>\.networking



Network interface configuration\. Compatible with NixOS networking\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## namespaces\.\<name>\.networking\.defaultGateway



The default gateway\. It can be left empty if it is auto-detected through DHCP\.
It can be specified as a string or an option set along with a network interface\.
Same type as NixOS networking\.defaultGateway\.



*Type:*
null or ((submodule) or string convertible to it)



*Default:*

```nix
null
```



*Example:*

```nix
{
  address = "131.211.84.1";
  interface = "enp3s0";
  source = "131.211.84.2";
}
```



## namespaces\.\<name>\.networking\.defaultGateway\.address



The default gateway address\.



*Type:*
string

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.defaultGateway\.interface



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

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.defaultGateway\.metric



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

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.defaultGateway\.source



The default source address\.



*Type:*
null or string



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.defaultGateway6



The default ipv6 gateway\. It can be left empty if it is auto-detected through DHCP\.
It can be specified as a string or an option set along with a network interface\.
Same type as NixOS networking\.defaultGateway6\.



*Type:*
null or ((submodule) or string convertible to it)



*Default:*

```nix
null
```



*Example:*

```nix
{
  address = "2001:4d0:1e04:895::1";
  interface = "enp3s0";
  source = "2001:4d0:1e04:895::2";
}
```



## namespaces\.\<name>\.networking\.defaultGateway6\.address



The default gateway address\.



*Type:*
string

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.defaultGateway6\.interface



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

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.defaultGateway6\.metric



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

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.defaultGateway6\.source



The default source address\.



*Type:*
null or string



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces



The configuration for each network interface\.

Please note that ` systemd.network.netdevs ` has more features
and is better maintained\. When building new things, it is advised to
use that instead\.
Same type as NixOS networking\.interfaces\.



*Type:*
attribute set of (submodule)



*Default:*

```nix
{ }
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.arp



Enable ARP on this interface\. Overrides veth-level and top-level arp\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.arpPrefill



Prefill ARP table with the peer’s MAC address\. Overrides veth-level and top-level arpPrefill\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4



Same type as NixOS networking\.interfaces\.\<name>\.ipv4\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.addresses



List of IPv4 addresses that will be statically assigned to the interface\.
Same type as NixOS networking\.interfaces\.\<name>\.ipv4\.addresses\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



*Example:*

```nix
[
  {
    address = "10.0.0.1";
    prefixLength = 16;
  }
  {
    address = "192.168.1.1";
    prefixLength = 24;
  }
]
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.addresses\.\*\.address



IPv4 address of the interface\. Leave empty to configure the
interface using DHCP\.



*Type:*
string

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.addresses\.\*\.prefixLength



Subnet mask of the interface, specified as the number of
bits in the prefix (` 24 `)\.



*Type:*
integer between 0 and 32 (both inclusive)

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes



List of extra IPv4 static routes that will be assigned to the interface\.

**Warning:** If the route type is the default ` unicast `, then the scope
is set differently depending on the value of ` networking.useNetworkd `:
the script-based backend sets it to ` link `, while networkd sets
it to ` global `\.

If you want consistency between the two implementations,
set the scope of the route manually with
` networking.interfaces.eth0.ipv4.routes = [{ options.scope = "global"; }] `
for example\.
Same type as NixOS networking\.interfaces\.\<name>\.ipv4\.routes\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



*Example:*

```nix
[
  {
    address = "10.0.0.0";
    prefixLength = 16;
  }
  {
    address = "192.168.2.0";
    prefixLength = 24;
    via = "192.168.1.1";
  }
]
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.address



IPv4 address of the network\.



*Type:*
string

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.options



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

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.prefixLength



Subnet mask of the network, specified as the number of
bits in the prefix (` 24 `)\.



*Type:*
integer between 0 and 32 (both inclusive)

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.type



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

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv4\.routes\.\*\.via



IPv4 address of the next hop\.



*Type:*
null or string



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6



Same type as NixOS networking\.interfaces\.\<name>\.ipv6\.



*Type:*
submodule



*Default:*

```nix
{ }
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.addresses



List of IPv6 addresses that will be statically assigned to the interface\.
Same type as NixOS networking\.interfaces\.\<name>\.ipv6\.addresses\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



*Example:*

```nix
[
  {
    address = "fdfd:b3f0:482::1";
    prefixLength = 48;
  }
  {
    address = "2001:1470:fffd:2098::e006";
    prefixLength = 64;
  }
]
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.addresses\.\*\.address



IPv6 address of the interface\. Leave empty to configure the
interface using DHCP\.



*Type:*
string

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.addresses\.\*\.prefixLength



Subnet mask of the interface, specified as the number of
bits in the prefix (` 64 `)\.



*Type:*
integer between 0 and 128 (both inclusive)

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes



List of extra IPv6 static routes that will be assigned to the interface\.
Same type as NixOS networking\.interfaces\.\<name>\.ipv6\.routes\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



*Example:*

```nix
[
  {
    address = "fdfd:b3f0::";
    prefixLength = 48;
  }
  {
    address = "2001:1470:fffd:2098::";
    prefixLength = 64;
    via = "fdfd:b3f0::1";
  }
]
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.address



IPv6 address of the network\.



*Type:*
string

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.options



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

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.prefixLength



Subnet mask of the network, specified as the number of
bits in the prefix (` 64 `)\.



*Type:*
integer between 0 and 128 (both inclusive)

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.type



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

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.ipv6\.routes\.\*\.via



IPv6 address of the next hop\.



*Type:*
null or string



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/tasks/network-interfaces.nix)



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.mtu



MTU size for packets leaving the interface\. Leave empty to use the default\.
Same type as NixOS networking\.interfaces\.\<name>\.mtu\.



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



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.netem



netem traffic shaping parameters\. Overrides veth-level netem\.



*Type:*
null or (submodule)



*Default:*

```nix
null
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.netem\.autoLimit



Compute queue limit from bandwidth-delay product\. Requires delayMs and rateMbit\. Defaults to false if not set on link or interface level\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.netem\.delayMs



One-way delay in milliseconds\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.netem\.limit



Queue size in packets\. Takes precedence over autoLimit\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.netem\.lossPercent



Packet loss percentage between 0 and 100 (e\.g\. 1 for 1%)\.



*Type:*
null or signed integer or floating point number



*Default:*

```nix
null
```



## namespaces\.\<name>\.networking\.interfaces\.\<name>\.netem\.rateMbit



Rate limit in Mbit/s\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## namespaces\.\<name>\.postSetup



Shell code to run inside this namespace before testbed postSetup\. Runs as root\.



*Type:*
string



*Default:*

```nix
""
```



## namespaces\.\<name>\.preSetup



Shell code to run inside this namespace after namespace is created\. Runs after testbed preSetup\. Runs as root\.



*Type:*
string



*Default:*

```nix
""
```



## namespaces\.\<name>\.scripts



Scripts to run in this namespace\. Background scripts are launched in parallel; foreground scripts run sequentially after all background scripts are started\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



## namespaces\.\<name>\.scripts\.\*\.packages



Packages prepended to PATH for this script only\.



*Type:*
list of package



*Default:*

```nix
[ ]
```



## namespaces\.\<name>\.scripts\.\*\.await



Wait for this script to finish before stopping the testbed\. Only applies to background scripts\.



*Type:*
boolean



*Default:*

```nix
false
```



## namespaces\.\<name>\.scripts\.\*\.exec



Script to run in this namespace\. May be multi-line\.



*Type:*
string



## namespaces\.\<name>\.scripts\.\*\.foreground



Run this script in the foreground without output redirection\. Runs after all background scripts are started\. Use for interactive shells or tools that require a terminal\.



*Type:*
boolean



*Default:*

```nix
false
```



## namespaces\.\<name>\.scripts\.\*\.shareEnv



Inherit environment variables from the testbed\. If the testbed inherits environment variables from the host, host environment becomes available\.



*Type:*
boolean



*Default:*

```nix
false
```



## namespaces\.\<name>\.scripts\.\*\.shareMount



Share the filesystem with the testbed\. If the testbed shares the host filesystem, host files become accessible\.



*Type:*
boolean



*Default:*

```nix
false
```



## namespaces\.\<name>\.scripts\.\*\.sharePath



Inherit PATH from the testbed\. If the testbed inherits PATH from the host, host tools become available\.



*Type:*
boolean



*Default:*

```nix
false
```



## namespaces\.\<name>\.scripts\.\*\.sharePid



Share the PID namespace with the testbed\.



*Type:*
boolean



*Default:*

```nix
false
```



## namespaces\.\<name>\.scripts\.\*\.shareWayland



Bind the Wayland display socket and graphics devices into the sandbox, enabling GUI applications\.



*Type:*
boolean



*Default:*

```nix
false
```



## namespaces\.\<name>\.stdout



Enable script output from the console\. Overrides top-level stdout\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## namespaces\.\<name>\.sysctl



Runtime parameters of the Linux kernel, as set by
` sysctl(8) `\.  Note that sysctl
parameters names must be enclosed in quotes
(e\.g\. ` "vm.swappiness" ` instead of
` vm.swappiness `)\.  The value of each
parameter may be a string, integer, boolean, or null
(signifying the option will not appear at all)\.
Same type as NixOS boot\.kernel\.sysctl\.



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



## namespaces\.\<name>\.sysctl\."net\.core\.rmem_max"



The maximum receive socket buffer size in bytes\. In case of conflicting values, the highest will be used\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/config/sysctl\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/config/sysctl.nix)



## namespaces\.\<name>\.sysctl\."net\.core\.wmem_max"



The maximum send socket buffer size in bytes\. In case of conflicting values, the highest will be used\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/config/sysctl\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/config/sysctl.nix)



## namespaces\.\<name>\.workDir



Working directory for this namespace’s scripts\. Relative to the testbed workDir if not absolute\.



*Type:*
null or string



*Default:*

```nix
null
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



Shell code to run after the setup phase (after namespaces, links, and routes are configured)\. Runs as root\.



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



Shell code to run before the setup phase (before namespaces and links are created)\. Runs as root\.



*Type:*
string



*Default:*

```nix
""
```



## shareEnv



Inherit all environment variables from the calling environment\. PATH is still controlled separately by sharePath\.



*Type:*
boolean



*Default:*

```nix
false
```



## shareMount



Bind the host filesystem into the sandbox\.



*Type:*
boolean



*Default:*

```nix
false
```



## sharePath



Prepend the system PATH\. Useful for accessing host tools not managed by Nix\. If the tool is not in the Nix store, shareMount may also be required\.



*Type:*
boolean



*Default:*

```nix
false
```



## sharePid



Share the PID namespace with the host\.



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



## stdout



Enable script output from the console for all namespaces\. Can be overridden per namespace\.



*Type:*
boolean



*Default:*

```nix
true
```



## sysctl



Runtime parameters of the Linux kernel, as set by
` sysctl(8) `\.  Note that sysctl
parameters names must be enclosed in quotes
(e\.g\. ` "vm.swappiness" ` instead of
` vm.swappiness `)\.  The value of each
parameter may be a string, integer, boolean, or null
(signifying the option will not appear at all)\.
Same type as NixOS boot\.kernel\.sysctl\. Can be overridden per namespace\.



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
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/config/sysctl\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/config/sysctl.nix)



## sysctl\."net\.core\.wmem_max"



The maximum send socket buffer size in bytes\. In case of conflicting values, the highest will be used\.



*Type:*
null or (unsigned integer, meaning >=0)



*Default:*

```nix
null
```

*Declared by:*
 - [/nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/config/sysctl\.nix](file:///nix/store/zkrz054gvl1dcxkw25d8lgx8l10px665-source/nixos/modules/config/sysctl.nix)



## veths



veth pairs to create between namespaces\.



*Type:*
list of (submodule)



*Default:*

```nix
[ ]
```



## veths\.\*\.a



First endpoint of this veth pair\.



*Type:*
submodule



## veths\.\*\.a\.iface



Interface name within the namespace\.



*Type:*
string



## veths\.\*\.a\.ns



Namespace or bridge for this endpoint\.



*Type:*
string



## veths\.\*\.arp



Enable ARP for both endpoints of this veth pair\. Overrides top-level arp\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\*\.arpPrefill



Prefill ARP table for both endpoints of this veth pair\. Overrides top-level arpPrefill\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\*\.b



Second endpoint of this veth pair\.



*Type:*
submodule



## veths\.\*\.b\.iface



Interface name within the namespace\.



*Type:*
string



## veths\.\*\.b\.ns



Namespace or bridge for this endpoint\.



*Type:*
string



## veths\.\*\.mtu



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



## veths\.\*\.netem



netem traffic shaping parameters applied to both endpoints\. Individual fields can be overridden per interface via networking\.interfaces\.



*Type:*
null or (submodule)



*Default:*

```nix
null
```



## veths\.\*\.netem\.autoLimit



Compute queue limit from bandwidth-delay product\. Requires delayMs and rateMbit\. Defaults to false if not set on link or interface level\.



*Type:*
null or boolean



*Default:*

```nix
null
```



## veths\.\*\.netem\.delayMs



One-way delay in milliseconds\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## veths\.\*\.netem\.limit



Queue size in packets\. Takes precedence over autoLimit\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## veths\.\*\.netem\.lossPercent



Packet loss percentage between 0 and 100 (e\.g\. 1 for 1%)\.



*Type:*
null or signed integer or floating point number



*Default:*

```nix
null
```



## veths\.\*\.netem\.rateMbit



Rate limit in Mbit/s\.



*Type:*
null or signed integer



*Default:*

```nix
null
```



## workDir



Default working directory for all namespace scripts\. Created if absent\. If the path contains ` {} `, it is replaced at runtime with a two-digit zero-padded run index (default ` 00 `), e\.g\. ` "./out/{}" ` with ` sudo nix run . 5 ` uses ` ./out/05 `\. Pass a range to run multiple times: ` sudo nix run . 1-5 `\.



*Type:*
null or string



*Default:*

```nix
null
```



## workDirEnsureEmpty



Abort if workDir exists and is not empty, preventing existing results from being overwritten\.



*Type:*
boolean



*Default:*

```nix
false
```


