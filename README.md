# Office Network Lab

A small office with staff, guests and servers on one switch. Each group has its own network, and the router decides who can reach what.

![Topology](images/topology.svg)

This is a lab. It runs in GNS3 on real Cisco IOS, not in a company network.

**No GNS3 or Cisco image?** You can still follow the whole lab: the device settings are in [`configs/`](configs), and the output of every test is in [`results/`](results).

## What it does

- **Four VLANs:** staff, guests, servers and management share one switch but are separate networks
- **Router on a stick:** one trunk link carries all the VLANs to the router, which routes between them
- **DHCP:** staff and guests get their addresses automatically
- **Guests are isolated:** they can use the Internet, but nothing inside the office
- **NAT:** staff and guests share one public address
- **Firewall:** replies from the Internet can enter, new connections cannot
- **Safe management:** SSH only, and only from the staff and management networks

## Networks

| VLAN | Name | Network | Internet | Reaches the servers |
| --- | --- | --- | --- | --- |
| 10 | Staff | 10.10.10.0/24 | Yes | Yes |
| 20 | Guests | 10.10.20.0/24 | Yes | No |
| 30 | Servers | 10.10.30.0/24 | No | - |
| 99 | Management | 10.10.99.0/24 | No | Yes |

## What was tested

| Test | Result | Output |
| --- | --- | --- |
| VLANs, trunk and DHCP | Each PC got an address from its own network | [01](results/01-vlans-and-dhcp.txt) |
| Staff | Reach the server and the Internet | [02](results/02-who-can-reach-what.txt) |
| Guests | Reach the Internet, and are refused everywhere inside | [02](results/02-who-can-reach-what.txt) |
| NAT | The provider sees only 198.51.100.2 | [03](results/03-nat-and-firewall.txt) |
| Ping from the Internet | Neither the router nor the PCs answer | [03](results/03-nat-and-firewall.txt) |
| Telnet, and SSH from the Internet | Refused. SSH from the management network works | [04](results/04-management-access.txt) |

## How it works

The switch adds a VLAN number to every frame it sends over the trunk. The router has one subinterface for each number, so one cable acts like four.

Guest traffic is checked when it enters the router. The order of the lines matters, because the first match wins:

```
ip access-list extended GUEST-IN
 permit udp any any eq bootps
 deny   ip any 10.10.0.0 0.0.255.255
 permit ip 10.10.20.0 0.0.0.255 any
```

A guest may ask for an address, may not talk to any office network, and may go anywhere else.

The Internet side blocks everything. `ip inspect` watches the connections that start inside, and lets only their replies back in.

## Run it

You need GNS3 and your own Cisco IOS image. Images belong to Cisco, so none is included here.

1. Clone the repository to a short path, such as `C:\labs`. Dynamips on Windows does not start from a very long path.
2. Put your c3725 image in the GNS3 images folder, under `IOS`. The project looks for `c3725-adventerprisek9-mz.124-15.T14.image`. If yours has another name, change the name in the `.gns3` file, which is plain text.
3. Open `gns3/office-network-lab.gns3`, start ISP, EDGE and SW1 and wait about a minute, then start the PCs. If a PC's console stays empty, the computer was too busy when that PC started. Stop the PC, wait a few seconds and start it again.
4. On STAFF-1, STAFF-2 and GUEST-1, run `ip dhcp`, one PC at a time. If the first try finds no server, run it again.
5. For SSH, create the key once on EDGE, in config mode: `crypto key generate rsa modulus 2048`

The login in the config, `admin` with `LAB-ONLY-PASS`, is for this lab only.

## Limits

- `ip cef` is off on EDGE because the emulator lost NAT traffic with it on. Leave it on with real hardware.
- The switch is a switch module inside a router, because that is what Dynamips can emulate. Some commands differ from a Catalyst switch, such as `show vlan-switch`.
- The console has no password, to keep the lab easy to open.
