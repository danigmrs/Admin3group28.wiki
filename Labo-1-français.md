# Labo 1 — Installation et configuration de Proxmox et pfSense

**Auteurs :** Daniel Guimaraes, Emilien Henskens    
**Groupe :** 28 

Oct 9, 2026

## Introduction

Ce document décrit l'infrastructure virtuelle du groupe 28 à l'issue du premier labo, ainsi que les procédures permettant de la reconstruire et de la faire évoluer.

L'infrastructure repose sur trois machines virtuelles hébergées par l'hyperviseur commun de l'école : un pare-feu pfSense qui route le trafic, et deux hyperviseurs Proxmox. Le labo 1 couvre le pare-feu, le premier hyperviseur et une machine virtuelle de test disposant d'un accès Internet complet.

Toutes les valeurs dérivent du numéro de groupe (GID = 28).

## État de l'infrastructure

<img width="1520" height="1112" alt="image" src="https://github.com/user-attachments/assets/2ca79dcc-3df3-405f-95cc-df3c25ed0980" />

### Zones L2

Cinq zones de niveau 2 relient les équipements. Elles sont partagées entre tous les groupes de la promotion, ce qui impose la segmentation par VLAN décrite plus loin.

| Zone | Rôle |
| --- | --- |
| stuWan | connectivité Internet |
| stuMgm | administration du pare-feu et des hyperviseurs |
| stuVmNet | réseau des machines virtuelles |

### Plan d'adressage

| Élément | Adresse | Formule |
| --- | --- | --- |
| pfSense — WAN | `172.31.90.28/24` | 172.31.90.GID |
| Passerelle et DNS du WAN | `172.31.90.254` | fixe |
| pfSense — MGM | `172.31.80.228/24` | 172.31.80.2GID |
| pfSense — VMNet | aucune adresse | port physique du VLAN |
| pfSense — OPT2 (VLAN 280) | `10.28.0.254/24` | 10.GID.0.254 |
| Plage DHCP des VM | `10.28.0.50` → `10.28.0.100` | — |
| Hyperviseur hyps2801 | `172.31.80.28/24` | 172.31.80.GID |
| Passerelle et DNS du management | `172.31.80.254` | fixe |
| VLAN ID | `280` | GID suivi d'un zéro |

### Équipements en place

| Nom | Rôle | Accès |
| --- | --- | --- |
| `fwns2801` | pare-feu et routeur pfSense | `https://172.31.80.228` |
| `hyps2801` | hyperviseur Proxmox VE | `https://172.31.80.28:8006` |
| `hyps2802` | second hyperviseur, non installé | — |
| `Labo1` | VM Debian de test | console Proxmox |

### Accès à l'infrastructure

Les sous-réseaux `172.31.80.0/24` et `172.31.90.0/24` ne sont joignables que depuis le jump server, atteint en RDP sur `193.190.65.82:33896` depuis une machine EPHEC ou via le VDI.

L'hyperviseur commun `https://hyp-01.lab.ephec-ti.be` reste accessible depuis n'importe quelle machine avec le compte `stu28`. Il fournit un accès console aux trois VM, qui sert de voie de secours lorsque la configuration réseau est inutilisable.

## Procédure 1 — Pare-feu pfSense

### Préparation

Depuis `https://hyp-01.lab.ephec-ti.be`, ouvrir la VM `fwns2801` et relever dans l'onglet Matériel les adresses MAC des trois cartes réseau. Dans la console pfSense, les interfaces apparaissent sous les noms `vtnet0`, `vtnet1` et `vtnet2` sans indication du bridge auquel elles appartiennent : la MAC est la seule correspondance fiable.

| Carte | Bridge | Deviendra |
| --- | --- | --- |
| net0 | stuWan | WAN |
| net1 | stuMgm | LAN, renommé MGM |
| net2 | stuVmNet | OPT1, renommé VMNet |

### Installation

Démarrer la VM et lancer l'installeur depuis l'onglet Console. À l'écran *WAN Network Mode Setup*, le mode par défaut est DHCP et les champs d'adressage sont masqués ; il faut d'abord basculer en statique avec la touche `M`, puis renseigner :

- IP address : `172.31.90.28/24`
- Default gateway : `172.31.90.254`
- DNS server : `172.31.90.254`
- Use local resolver : `false`

Aucune interface LAN n'est nécessaire à ce stade : choisir `none`. Poursuivre l'installation puis redémarrer.

### Assignation des interfaces

Au menu console, l'option `1` assigne les interfaces. Répondre `n` à la question des VLAN, qui seront créés depuis la GUI, puis désigner chaque interface par son nom. Une simple validation à la question du LAN signifie « aucune interface supplémentaire » et non « valeur par défaut ».

```
WAN  -> vtnet0
LAN  -> vtnet1
OPT1 -> vtnet2
```

L'option `2` adresse ensuite l'interface LAN : `172.31.80.228`, masque `24`, aucune passerelle, pas d'IPv6 et surtout pas de serveur DHCP. L'option `14` active SSH, utile pour les tests.

### Configuration par la GUI

La GUI devient accessible depuis le jump server à l'adresse `https://172.31.80.228`, avec les identifiants par défaut `admin` / `pfsense`. Le certificat est auto-signé, l'avertissement du navigateur est normal.

Le wizard de première connexion demande le nom d'hôte, le DNS `172.31.90.254` et un nouveau mot de passe administrateur. Sur l'écran WAN, décocher *Block RFC1918 Private Networks* et *Block bogon networks* : tout le trafic de l'infrastructure utilise un adressage privé et serait sinon rejeté.

L'interface nommée LAN par pfSense est en réalité le réseau d'administration. Pour lever l'ambiguïté, on la renomme MGM et OPT1 devient VMNet.

### Segmentation par VLAN

La zone `stuVmNet` étant partagée entre tous les groupes, les machines virtuelles doivent être isolées dans un VLAN dédié. L'identifiant du groupe 28 est **280**.

1. **Interfaces → Assignments → VLANs** : créer un VLAN de tag `280` sur l'interface parent `vtnet2`.
2. **Interfaces → Assignments** : ajouter ce VLAN comme nouvelle interface, qui devient OPT2.
3. **Interfaces → OPT2** : activer l'interface, type *Static IPv4*, adresse `10.28.0.254/24`, aucune passerelle amont. Cette adresse sera la passerelle des futures VM.
4. **Firewall → Rules → OPT2** : ajouter une règle *allow any/any*. Sans elle, pfSense bloque tout ce qui entre par cette interface et les VM n'atteindraient pas Internet.
5. **Services → DHCP Server → OPT2** : activer le service et définir la plage `10.28.0.50` → `10.28.0.100`.

L'interface VMNet reste activée mais sans adresse : elle sert uniquement de support physique à la sous-interface VLAN posée dessus. Lui attribuer une adresse la placerait sur le segment non tagué, partagé avec les autres groupes.

### Validation

Dans **Diagnostics → Ping**, avec le WAN comme source, `8.8.8.8` puis `www.google.com` doivent tous deux répondre. Un échec sur l'adresse IP indique un problème de passerelle par défaut ; un échec limité au nom de domaine indique un problème de DNS.

## Procédure 2 — Hyperviseur Proxmox

### Installation

La VM `hyps2801` dispose de quatre cartes réseau ; relever au préalable les MAC de celles connectées à `stuMgm` et à `stuVmNet`.

Choisir l'installation graphique. Le disque cible est celui de **8 Go** : les deux disques de 17 Go doivent rester intacts pour le volume ZFS. La configuration réseau porte sur l'interface de management :

| Champ | Valeur |
| --- | --- |
| Interface de management | celle dont la MAC correspond à stuMgm |
| FQDN | `hyps2801.lab.ephec-ti.be` |
| Adresse IP | `172.31.80.28/24` |
| Passerelle | `172.31.80.254` |
| DNS | `172.31.80.254` |

L'avertissement d'espace disque faible peut être ignoré. La GUI est ensuite accessible depuis le jump server à l'adresse `https://172.31.80.28:8006`, compte `root`, realm Linux PAM.

### Bridge pour le réseau des VM

Un bridge Linux est un commutateur virtuel : y raccorder l'interface d'une machine virtuelle revient à brancher un câble sur un switch. Celui-ci étend la connectivité au-delà de l'hyperviseur en y intégrant le port physique relié à `stuVmNet`.

**System → Network → Create → Linux Bridge** :

| Champ | Valeur |
| --- | --- |
| Name | `vmnets` |
| IPv4/CIDR | vide |
| VLAN aware | activé |
| Bridge ports | l'interface reliée à stuVmNet |

Sous Proxmox 9, les interfaces portent les noms `nic0` à `nic3`, le nom système (`enp0s18` et suivants) figurant en colonne *Alternative Name*. C'est le nom court qui doit être saisi dans le champ *Bridge ports*. Sur `hyps2801`, `nic1` correspond à `stuVmNet`.

Le bouton **Apply Configuration** est indispensable : sans lui, la configuration est écrite dans `/etc/network/interfaces.new` et reste inactive.

### Volume de stockage

**Disks → ZFS → Create: ZFS** : un volume nommé `ZFS` en RAID 1 (*Mirror*) sur les deux disques de 17 Go, compression active, ashift 12. Le miroir assure la redondance des disques de VM si l'un des deux tombe.

### Image d'installation

Sous **local → ISO Images → Download from URL**, télécharger l'image *netinst* de Debian :

```
https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.7.0-amd64-netinst.iso
```

Le bouton *Query URL* doit être actionné avant le téléchargement : il interroge l'URL pour en récupérer le nom et la taille. La version *netinst* est préférée compte tenu de l'espace disque réduit. Un téléchargement qui aboutit confirme au passage que l'hyperviseur dispose d'un accès Internet via le pare-feu.

## Procédure 3 — Validation et déploiement

### Validation du VLAN

Avant de créer la première machine virtuelle, on vérifie que la chaîne complète fonctionne en raccordant temporairement l'hyperviseur lui-même au réseau des VM.

Dans **System → Network → Create → Linux VLAN**, créer une interface nommée `vmnets.280` — le nom suffit à déduire l'interface parent et le tag — et lui attribuer l'adresse `10.28.0.253/24`. Appliquer la configuration, puis depuis le shell :

```
ping -c4 10.28.0.254
```

Une réponse confirme que le bridge, le tag VLAN, la zone `stuVmNet` et la sous-interface pfSense sont cohérents.

Cette adresse doit ensuite être **retirée immédiatement**. Les bonnes pratiques veulent qu'aucune adresse ne subsiste sur les sous-réseaux non techniques : en conserver une reviendrait à exposer l'interface de management sur le réseau des machines virtuelles.

### Création de la machine virtuelle

Les paramètres par défaut conviennent, à trois exceptions près :

| Onglet | Paramètre | Valeur |
| --- | --- | --- |
| OS | ISO | l'image netinst téléchargée |
| Disks | Bus/Device | VirtIO Block |
| Disks | Taille et stockage | 8 Go sur `ZFS` |
| Network | Bridge | `vmnets` |
| Network | VLAN Tag | `280` |
| Network | Firewall | désactivé |

Le tag VLAN doit être identique à celui configuré sur le pare-feu. Les images ISO n'apparaissent que sous le stockage `local` ; le volume `ZFS` ne contient que les disques de VM.

### Installation de Debian

L'installation suit le déroulement habituel. L'étape de configuration réseau constitue le test réel du dispositif : la machine doit obtenir automatiquement une adresse comprise entre `10.28.0.50` et `10.28.0.100`. Un échec à ce stade signale une incohérence en amont et il est inutile de poursuivre.

Compte tenu des 8 Go de disque, la sélection de logiciels se limite au serveur SSH et aux utilitaires standard, sans environnement de bureau.

### Résultat attendu

```
ping -c3 10.28.0.254      # passerelle du VMNet
ping -c3 8.8.8.8          # accès Internet
ping -c3 deb.debian.org   # résolution DNS
apt update
```

Le labo est considéré comme réussi lorsque la machine Debian dispose d'un accès Internet complet.

## Exploitation

### Modifications courantes

**Changer l'identifiant de VLAN** suppose trois modifications cohérentes : le tag dans pfSense (Interfaces → Assignments → VLANs), la sous-interface de validation sur Proxmox si elle existe, et le champ *VLAN Tag* de chaque machine virtuelle. Le bridge `vmnets` n'est pas concerné : étant déclaré *VLAN aware* sur la plage 2–4094, il laisse passer n'importe quel tag sans en porter aucun.

**Changer le sous-réseau des VM** se fait dans l'ordre suivant : adresse de l'interface OPT2 d'abord, plage DHCP ensuite — celle-ci doit appartenir au nouveau sous-réseau, faute de quoi l'enregistrement est refusé — puis renouvellement des baux côté VM.

**Ajouter un second réseau de VM** reprend la procédure du VLAN 280 : nouveau tag, nouvelle interface OPT3, adresse, règle de pare-feu et éventuellement DHCP. Le bridge Proxmox reste inchangé.

**Isoler deux réseaux entre eux** repose sur l'ordre des règles, pfSense les évaluant de haut en bas avec arrêt à la première correspondance : une règle *Block* vers le réseau à isoler doit être placée au-dessus de la règle *Pass* vers toute destination.

### Dépannage

Le diagnostic consiste à remonter la chaîne depuis la machine virtuelle ; chaque test réussi élimine tout ce qui se trouve en amont.

| Test | Si l'étape échoue |
| --- | --- |
| Obtention d'une adresse DHCP | tag VLAN de la VM, ou service DHCP sur OPT2 |
| Ping vers `10.28.0.254` | bridge non *VLAN aware*, ou tag incohérent |
| Ping vers `8.8.8.8` | règle de pare-feu sur OPT2, ou passerelle WAN non définie par défaut |
| Résolution de noms | configuration DNS |

Deux causes d'erreur reviennent systématiquement. La première est l'oubli du bouton *Apply Configuration* ou *Apply Changes* : Proxmox comme pfSense enregistrent les modifications sans les appliquer, et une configuration correcte peut rester inactive. La seconde est l'identification d'une interface par son numéro plutôt que par son adresse MAC : l'ordre des cartes côté hyperviseur ne correspond pas nécessairement à celui observé dans le système invité.

### Accès de secours

L'onglet Console des machines virtuelles sur `hyp-01.lab.ephec-ti.be` équivaut à un accès physique et reste disponible quelle que soit la configuration réseau. Dans la console pfSense, l'option `15` restaure une configuration antérieure, et l'option `3` réinitialise le compte administrateur sans toucher au reste de la configuration.

### 
