# 01-ONOS Controller

## Introduction

This scenario contains an example of usage of a built-in ONOS application.

In particular, it replicates the `01-pox-controller` topology and shows how to enable the ONOS reactive forwarding (`org.onosproject.fwd`) application in place of POX's `forwarding.l2_learning`.

## Lab

![Network Scenario](../images/image1.png)

### Test the implementation

To run the network scenario, open a terminal in the scenario directory and type:

```bash
kathara lstart
# or if you are running kathará in a virtual environment
# python -m kathara lstart
```

Wait until the `controller` terminal finishes initializing ONOS (`ONOS is READY!`). At startup, ONOS loads its base OpenFlow, Web GUI, and ProxyARP applications (`drivers`, `openflow`, `gui2`, `proxyarp`), while leaving reactive forwarding (`org.onosproject.fwd`) inactive.

Open the `h1` terminal and try to ping `h2`:

```bash
ping 10.0.2.2
```

Unlike an unconnected Open vSwitch (which falls back to standalone L2 learning), `s1` is already connected to ONOS over OpenFlow 1.3 (`ovs-vsctl show` reports `is_connected: true`). Because reactive forwarding is not active yet, ICMP packets are not forwarded between `h1` and `h2`, and `s1` only contains ONOS's default control-plane packet-in rules (for LLDP, BDDP, and ARP):

```bash
ovs-ofctl -O OpenFlow13 dump-flows s1
```

You will obtain in `s1` only the base packet-in rules:

```text
OFPST_FLOW reply (OF1.3) (xid=0x2):
 cookie=0x10000a0a8fa03, duration=2.683s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40000,dl_type=0x88cc actions=CONTROLLER:65535,clear_actions
 cookie=0x10000fa617004, duration=2.683s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40000,dl_type=0x8942 actions=CONTROLLER:65535,clear_actions
 cookie=0x10000e612a7eb, duration=2.676s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40000,arp actions=CONTROLLER:65535,clear_actions
```

To enable the `org.onosproject.fwd` reactive forwarding application, log into the ONOS CLI from `root@controller` (password: `rocks`):

```bash
onos
```

![ONOS CLI](../images/onos-logged-in.png)

At the `onos@root >` prompt, activate reactive forwarding:

```text
app activate org.onosproject.fwd
```

Now retry pinging `h2` from `h1`:

```bash
ping 10.0.2.2
```

While the ping is running (or within 10 seconds, before the reactive `idle_timeout` expires), inspect the OpenFlow 1.3 flow table on `s1`:

```bash
ovs-ofctl -O OpenFlow13 dump-flows s1
```

You will obtain in `s1` something like:

```text
OFPST_FLOW reply (OF1.3) (xid=0x2):
 cookie=0x10000a0a8fa03, duration=10.531s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40000,dl_type=0x88cc actions=CONTROLLER:65535,clear_actions
 cookie=0x10000fa617004, duration=10.531s, table=0, n_packets=0, n_bytes=0, send_flow_rem priority=40000,dl_type=0x8942 actions=CONTROLLER:65535,clear_actions
 cookie=0x10000e612a7eb, duration=10.524s, table=0, n_packets=2, n_bytes=84, send_flow_rem priority=40000,arp actions=CONTROLLER:65535,clear_actions
 cookie=0x10000c770ed24, duration=5.239s, table=0, n_packets=1, n_bytes=98, send_flow_rem priority=5,ip actions=CONTROLLER:65535,clear_actions
 cookie=0x5d00004304435f, duration=2.142s, table=0, n_packets=1, n_bytes=98, send_flow_rem priority=10,in_port=2,dl_src=00:00:00:00:00:02,dl_dst=00:00:00:00:00:01 actions=output:1
 cookie=0x5d00004946889b, duration=2.142s, table=0, n_packets=2, n_bytes=196, send_flow_rem priority=10,in_port=1,dl_src=00:00:00:00:00:01,dl_dst=00:00:00:00:00:02 actions=output:2
```

You can also inspect the discovered topology, devices, hosts, and active flows from the ONOS Web GUI on your host machine:

* **URL:** `http://localhost:8181/onos/ui`
* **Username:** `onos`
* **Password:** `rocks`
* *(Tip: Press `H` on your keyboard in the topology view to toggle host visibility.)*

To undeploy the network scenario, open a terminal in the scenario directory and type:

```bash
kathara lclean
```
