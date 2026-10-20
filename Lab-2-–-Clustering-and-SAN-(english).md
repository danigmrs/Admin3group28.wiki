<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 2 – Clustering and SAN (Group 28)</h1>
<p><strong>Students:</strong> <br><em>Daniel Guimaraes</em> <br> <em>Emilien Henskens</em> <br>
<strong>Group:</strong> 28 <br>
<strong>Date:</strong> <em>20/10/26</em></p>
<hr>
<h2>1. Current state of the infrastructure</h2>
<h3>1.1 Overview</h3>
<p>At the end of this lab, group 28's infrastructure consists of:</p>
<ul>
<li>a pfSense firewall (<code>fwns2801</code>) that routes the networks and provides DHCP to the VMs;</li>
<li>two Proxmox VE 9 hypervisors (<code>hyps2801</code> and <code>hyps2802</code>), joined in the cluster <code>cluster-28</code>;</li>
<li>a shared SAN storage, reachable over iSCSI by both nodes;</li>
<li>two Debian 13 VMs, spread over the two nodes, communicating through VLAN 280.</li>
</ul>
<p>The firewall and both hypervisors are themselves VMs hosted on the EPHEC physical hypervisor <strong>hyp-06</strong> (interface: <code>https://hyp-01.lab.ephec-ti.be</code>, user <code>stu28</code>).</p>
<h3>1.2 Network diagram</h3>
<pre><code>                         Internet
                            |
                       [fwnu0001]
                            | stuWan (172.31.90.0/24)
                            | .28
                     +--------------+
                     |  fwns2801    |  MGM .228
     stuMgm ---------|  (pfSense)   |------------------------------+
  172.31.80.0/24     +--------------+                              |
        |                   | stuVmNet - VLAN 280                  |
        |                   | 10.28.0.254 (gateway + DHCP)         |
        |                   |                                      |
        |      +------------+-------------+                        |
        |      |                          |                        |
   .28  |  +---+-------------+     +------+----------+    .128     |
        +--|    hyps2801     |     |    hyps2802     |-------------+
           |  VM 100 (Labo1) |     |  VM 101 (Labo2) |
           +--+----------+---+     +---+---------+---+
              |          |             |         |
   stuMig     | .28      |   .128      |         |
   10.250.1.0/24 --------+-------------+         |
              |   (Corosync + migrations)        |
   stuSan     | .28                        .128  |
   10.250.0.0/24 (MTU 9000) -----------------------------&gt; iSCSI portal
                                                          10.250.0.206
</code></pre>
<h3>1.3 Addressing plan</h3>

Device | Network / Bridge | Address | Notes
-- | -- | -- | --
fwns2801 – WAN | stuWan | 172.31.90.28/24 | GW and DNS: 172.31.90.254
fwns2801 – MGM | stuMgm | 172.31.80.228/24 | Firewall management interface
fwns2801 – OPT2 (VLAN 280) | stuVmNet | 10.28.0.254/24 | VM gateway, DHCP 10.28.0.50 → .100
hyps2801 – management | vmbr0 | 172.31.80.28/24 | GW and DNS: 172.31.80.254
hyps2801 – san | san | 10.250.0.28/24 | MTU 9000
hyps2801 – migration | migration | 10.250.1.28/24 | Cluster Link 0
hyps2802 – management | vmbr0 | 172.31.80.128/24 | GW and DNS: 172.31.80.254
hyps2802 – san | san | 10.250.0.128/24 | MTU 9000
hyps2802 – migration | migration | 10.250.1.128/24 | Cluster Link 0
iSCSI portal (SAN) | stuSan | 10.250.0.206 | Provided by hyp-06
VM 100 – Labo1 | vmnets, tag 280 | 10.28.0.50 (DHCP) |  
VM 101 – Labo2 | vmnets, tag 280 | 10.28.0.52 (DHCP) |  


<hr>
<h2>3. Issues encountered and solutions</h2>
<h3>Unable to create VM 101: <code>zfs error: out of space</code></h3>
<p><strong>Cause.</strong> The ZFS pool (2 × 16 GB mirror, about 15 GB usable) was reserving the full 8 GB of VM 100's disk. This is the default "thick" provisioning behavior.</p>
<p><strong>Solution.</strong></p>
<ol>
<li>Remove the reservation on the existing disk:
<pre><code>zfs set refreservation=none ZFS/vm-100-disk-0
</code></pre></li>
<li>Enable <strong>Thin provision</strong> on the <code>ZFS</code> storage (Datacenter &gt; Storage).</li>
</ol>
<p><strong>Known risk.</strong> The pool is overcommitted (16 GB promised for about 15 GB available). Its usage must be monitored with <code>zfs list</code> and kept below 80%.</p>
<h3>hyps2802 unreachable at 172.31.80.128</h3>
<p><strong>Cause.</strong> During installation, the values suggested by DHCP were not replaced. The node was named <code>pve</code> and had the IP <code>172.31.80.51</code>.</p>
<p><strong>Solution.</strong> Since the machine was new and empty, the configuration was fixed without reinstalling:</p>
<pre><code>sed -i 's/^172\.31\.80\.51 .*/172.31.80.128 hyps2802.lab.ephec-ti.be hyps2802/' /etc/hosts
sed -i 's/172\.31\.80\.51/172.31.80.128/' /etc/network/interfaces
echo hyps2802 &gt; /etc/hostname
reboot
# after reboot:
rm -rf /etc/pve/nodes/pve
pvecm updatecerts --force
systemctl restart pveproxy
</code></pre>
<h3>Jumbo frame ping: <code>message too long</code></h3>
<p><strong>Cause.</strong> The <code>san</code> interface was still at MTU 1500, because the MTU of the physical interface <code>nic3</code> had not been changed and/or the configuration had not been applied.</p>
<p><strong>Solution.</strong> Set both <code>nic3</code> <strong>and</strong> <code>san</code> to MTU 9000, then click <strong>Apply Configuration</strong>.</p>
<h3>Migration and ISO</h3>
<p>A VM whose CD drive points to an ISO on the <code>local</code> storage cannot migrate, because that file does not exist on the other node. The ISO must be detached before migrating.</p>
<hr>
<h2>4. Notes and best practices</h2>
<ul>
<li><strong>Two-node quorum</strong>: if one node is down, the other loses quorum and blocks changes (starting VMs, configuration). Both nodes must therefore stay powered on.</li>
<li><strong>Traffic separation</strong>: management, VMs, cluster/migration and storage each have their own network. This prevents one type of traffic from disrupting another, especially Corosync, which is very latency-sensitive.</li>
<li><strong>Shared storage</strong>: with <code>san-28</code>, a VM can change node without copying its disk. This is the prerequisite for high availability (HA).</li>
<li>The <code>san</code> and <code>migration</code> bridges carry an IP for technical reasons only. No management service should be deliberately exposed on these networks.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>