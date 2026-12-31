# VLAN and VLSM lab in Cisco Packet Tracer

A school network with three VLANs, private addressing split with VLSM and inter-VLAN routing on a router on a stick. University assignment for Computer Networks I at UERJ, taught by Prof. Fred Sauer. The report and the file comments are in Portuguese.

![Topology in Packet Tracer](relatorio/latex/prints/topologia.png)

## Addressing

The block is 192.168.0.0/22, allocated from the largest subnet to the smallest. Each subnet needs one address more than its number of hosts, for the gateway.

| VLAN | Group    | Hosts required | Subnet         | Gateway     | Usable hosts |
|------|----------|---------------:|----------------|-------------|-------------:|
| 30   | Visitors |            500 | 192.168.0.0/23 | 192.168.0.1 |          510 |
| 20   | Students |            200 | 192.168.2.0/24 | 192.168.2.1 |          254 |
| 10   | Teachers |             60 | 192.168.3.0/26 | 192.168.3.1 |           62 |

192.168.3.64/26 and 192.168.3.128/25 are left free.

## Topology

One ISR 4331 router, three Catalyst 2960-24TT switches and six PCs.

- On SW1 and SW2, access ports Fa0/11, Fa0/18 and Fa0/6 belong to VLANs 10, 20 and 30
- SW1 Fa0/1 and SW2 Fa0/3 are trunks to SW3
- SW3 Gig0/1 is a trunk to the router, which has one 802.1Q subinterface per VLAN on G0/0/0

## Open and test

Open `packet-tracer/Lab_VLANs_VLSM_Gabriel_Andre_de_Lima_Silva.pkt` in Cisco Packet Tracer 8.2.2 or later and wait for the links to turn green. From PC1:

```
ping 192.168.3.11
ping 192.168.2.11
tracert 192.168.2.11
```

The first ping stays inside VLAN 10. The second one crosses the router, so the reply arrives with TTL 127 instead of 128. On the devices, `show vlan brief`, `show interfaces trunk` and `show ip route` show the configuration.

If the file does not open in your version, `configs/comandos_lab_vlans_vlsm.txt` has the commands to build the network from scratch.

![show vlan brief and show interfaces trunk on SW3](relatorio/latex/prints/sw3.png)

![Ping and tracert on PC1](relatorio/latex/prints/pc1.png)

## Layout

```
packet-tracer/   the finished network
configs/         startup-config of each device and the build commands
relatorio/       report in PDF, XeLaTeX sources and test screenshots
```

The [report](relatorio/Lab_VLANs_VLSM_Gabriel_Andre_de_Lima_Silva.pdf) has the VLSM calculations in binary, each command explained and the analysis of a ping in simulation mode.
