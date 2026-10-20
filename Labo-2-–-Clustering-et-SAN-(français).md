<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Labo 2 – Clustering et SAN (Groupe 28)</h1>
<p><strong>Étudiants :</strong> <br> <em>Daniel Guimaraes</em>  <br>
<em>Emilien Henskens</em>  <br>                  
<strong>Groupe :</strong> 28 <br>
Date de réalisation :</strong> <em>20/10/26</em></p>
<hr>
<h2>1. État actuel de l'infrastructure</h2>
<h3>1.1 Vue d'ensemble</h3>
<p>À l'issue de ce labo, l'infrastructure du groupe 28 comprend :</p>
<ul>
<li>un firewall pfSense (<code>fwns2801</code>) qui route les réseaux et fournit le DHCP aux VMs ;</li>
<li>deux hyperviseurs Proxmox VE 9 (<code>hyps2801</code> et <code>hyps2802</code>), réunis dans le cluster <code>cluster-28</code> ;</li>
<li>un stockage SAN partagé accessible en iSCSI par les deux nœuds ;</li>
<li>deux VMs Debian 13 réparties sur les deux nœuds, qui communiquent via le VLAN 280.</li>
</ul>
<p>Le firewall et les deux hyperviseurs sont eux-mêmes des VMs hébergées sur l'hyperviseur physique de l'EPHEC <strong>hyp-06</strong> (interface : <code>https://hyp-01.lab.ephec-ti.be</code>, utilisateur <code>stu28</code>).</p>
<h3>1.2 Schéma réseau</h3>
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
        |                   | 10.28.0.254 (passerelle + DHCP)      |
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
   10.250.0.0/24 (MTU 9000) -----------------------------&gt; Portail iSCSI
                                                          10.250.0.206
</code></pre>
<h3>1.3 Plan d'adressage</h3>

Équipement | Réseau / Bridge | Adresse | Remarque
-- | -- | -- | --
fwns2801 – WAN | stuWan | 172.31.90.28/24 | GW et DNS : 172.31.90.254
fwns2801 – MGM | stuMgm | 172.31.80.228/24 | Interface d'administration du firewall
fwns2801 – OPT2 (VLAN 280) | stuVmNet | 10.28.0.254/24 | Passerelle des VMs, DHCP 10.28.0.50 → .100
hyps2801 – management | vmbr0 | 172.31.80.28/24 | GW et DNS : 172.31.80.254
hyps2801 – san | san | 10.250.0.28/24 | MTU 9000
hyps2801 – migration | migration | 10.250.1.28/24 | Link 0 du cluster
hyps2802 – management | vmbr0 | 172.31.80.128/24 | GW et DNS : 172.31.80.254
hyps2802 – san | san | 10.250.0.128/24 | MTU 9000
hyps2802 – migration | migration | 10.250.1.128/24 | Link 0 du cluster
Portail iSCSI (SAN) | stuSan | 10.250.0.206 | Fourni par hyp-06
VM 100 – Labo1 | vmnets, tag 280 | 10.28.0.50 (DHCP) |  
VM 101 – Labo2 | vmnets, tag 280 | 10.28.0.52 (DHCP) |  


<hr>
<h2>3. Problèmes rencontrés et solutions</h2>
<h3>Création de la VM 101 impossible : <code>zfs error: out of space</code></h3>
<p><strong>Cause.</strong> Le pool ZFS (miroir de 2 × 16 Go, environ 15 Go utiles) réservait la totalité des 8 Go du disque de la VM 100. C'est le comportement par défaut, en provisionnement « épais ».</p>
<p><strong>Solution.</strong></p>
<ol>
<li>Libérer la réservation du disque existant :
<pre><code>zfs set refreservation=none ZFS/vm-100-disk-0
</code></pre></li>
<li>Activer <strong>Thin provision</strong> sur le stockage <code>ZFS</code> (Datacenter &gt; Storage).</li>
</ol>
<p><strong>Risque connu.</strong> Le pool est en surengagement (16 Go promis pour environ 15 Go disponibles). Il faut surveiller son occupation avec <code>zfs list</code> et rester sous 80 %.</p>
<h3>hyps2802 inaccessible sur 172.31.80.128</h3>
<p><strong>Cause.</strong> Pendant l'installation, les valeurs proposées par DHCP n'ont pas été remplacées. Le nœud s'appelait <code>pve</code> et avait l'IP <code>172.31.80.51</code>.</p>
<p><strong>Solution.</strong> La machine étant neuve et vide, la configuration a été corrigée sans réinstaller :</p>
<pre><code>sed -i 's/^172\.31\.80\.51 .*/172.31.80.128 hyps2802.lab.ephec-ti.be hyps2802/' /etc/hosts
sed -i 's/172\.31\.80\.51/172.31.80.128/' /etc/network/interfaces
echo hyps2802 &gt; /etc/hostname
reboot
# après le redémarrage :
rm -rf /etc/pve/nodes/pve
pvecm updatecerts --force
systemctl restart pveproxy
</code></pre>
<h3>Ping jumbo frame : <code>message too long</code></h3>
<p><strong>Cause.</strong> L'interface <code>san</code> était restée en MTU 1500, parce que le MTU de l'interface physique <code>nic3</code> n'avait pas été modifié et/ou la configuration n'avait pas été appliquée.</p>
<p><strong>Solution.</strong> Régler <code>nic3</code> <strong>et</strong> <code>san</code> à MTU 9000, puis cliquer sur <strong>Apply Configuration</strong>.</p>
<h3>Migration et ISO</h3>
<p>Une VM dont le lecteur CD pointe vers une ISO du stockage <code>local</code> ne peut pas migrer, car ce fichier n'existe pas sur l'autre nœud. Il faut détacher l'ISO avant la migration.</p>
<hr>
<h2>4. Remarques et bonnes pratiques</h2>
<ul>
<li><strong>Quorum à deux nœuds</strong> : si un nœud est éteint, l'autre perd le quorum et bloque les modifications (démarrage de VM, configuration). Les deux nœuds doivent donc rester allumés.</li>
<li><strong>Séparation des flux</strong> : management, VMs, cluster/migration et stockage ont chacun leur réseau. Cela évite qu'un trafic en gêne un autre, en particulier Corosync, très sensible à la latence.</li>
<li><strong>Stockage partagé</strong> : avec <code>san-28</code>, une VM peut changer de nœud sans recopier son disque. C'est le prérequis pour la haute disponibilité (HA).</li>
<li>Les bridges <code>san</code> et <code>migration</code> portent une IP par nécessité technique. Aucun service d'administration ne doit être exposé volontairement sur ces réseaux.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>