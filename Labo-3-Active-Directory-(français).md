# Labo 3 – Active Directory · Groupe 28
 
**Auteurs :** <br> Daniel GUIMARAES <br> Emiliens HENSKENS <br> **Rédigé le :** 23–24/11/2026 
 
**Objectif :** ajouter un domaine Active Directory à l'infrastructure (pfSense + cluster Proxmox `cluster-28` + SAN), avec un contrôleur de domaine et un poste client dans deux sous-réseaux distincts, puis appliquer des GPO (NTP, mots de passe, RDP).
 
---
 
## 1. État de l'infrastructure
 
```mermaid
flowchart LR
    FW["pfSense fwns2801<br/>OPT2 VLAN 280 : 10.28.0.254<br/>+ alias 10.28.1.254"]
    subgraph V280["stuVmNet – VLAN 280"]
        DC["dc2801 · 10.28.0.10<br/>(hyps2801)"]
        PC["cli2801 · 10.28.1.10<br/>(hyps2802)"]
    end
    FW --- DC
    FW --- PC
    FW --- MGM["stuMgm 172.31.80.0/24<br/>hyps2801 .28 · hyps2802 .128"]
```
*Figure 1 – Schéma logique (seuls les éléments du labo 3 sont détaillés).*
 
| Sous-réseau | VLAN | Passerelle | Machines |
|---|---|---|---|
| SERVEURS 10.28.0.0/24 | 280 | 10.28.0.254 | dc2801 (10.28.0.10), Debian (10.28.0.50) |
| CLIENTS 10.28.1.0/24 | 280 | 10.28.1.254 (IP alias) | cli2801 (10.28.1.10) |
 
| VM | Nœud | Système | Matériel | DNS |
|---|---|---|---|---|
| 102 dc2801 | hyps2801 | Windows Server 2025 Eval (Desktop Experience) | q35, UEFI, TPM 2.0, 2 vCPU, 4 Go, disque 50 Go sur `san-28`, NIC VirtIO tag 280 | 127.0.0.1 |
| 103 cli2801 | hyps2802 | idem | idem | 10.28.0.10 |
 
**Stockage :** `san-28` (LVM sur iSCSI, partagé) pour les disques des VM ; `isos` (répertoire ext4 sur `/dev/vdb`, présent sur chaque nœud mais **non partagé**) pour les ISO.
 
**Active Directory :**
- domaine `groupe28.lab` (NetBIOS `GROUPE28`), sur le DC `dc2801`, qui détient les 5 rôles FSMO ;
- rôles installés : AD DS, DNS (redirecteur → 10.28.0.254), DHCP (autorisé ⚠️ *pas d'étendue active*), serveur de fichiers ;
- OU : `OU-Users` (utilisateur `dguimaraes`), `OU-Groups` (groupe `students`, global, sécurité), `OU-Computers` (CLI2801).
| GPO | Liée à | Effet |
|---|---|---|
| Default Domain Policy | domaine | Mots de passe : complexité, 12 caractères, 90 jours, historique de 5 |
| GPO-NTP | Domain Controllers | Le DC se synchronise sur `be.pool.ntp.org` et sert l'heure au domaine |
| GPO-RDP-Students | OU-Computers | Active le RDP, ouvre le pare-feu, ajoute `students` à *Remote Desktop Users* |
 
---
 
## 2. Procédures
 
### 2.1 Stockage Proxmox
1. Déplacer les disques encore sur ZFS : *VM → Matériel → Disque → Déplacer le stockage* → `san-28`, en cochant *Supprimer la source*.
2. *Datacenter → Stockage* : supprimer ZFS. Puis *nœud → Disques → ZFS → Plus → Détruire*, en cochant *Nettoyer les disques*.
3. Sur **chaque** nœud : *Disques → Répertoire → Créer* (`/dev/vdb`, ext4, nom `isos`, case *Ajouter le stockage* **décochée**).
4. Une seule fois : *Datacenter → Stockage → Ajouter → Répertoire* (ID `isos`, chemin `/mnt/pve/isos`, contenu *Image ISO* + *Image disque*, tous les nœuds).
5. Sur chaque nœud : *isos → Images ISO → Télécharger depuis l'URL* → ISO Windows Server 2025 et `virtio-win.iso`.
> **Pourquoi ?** ZFS ne peut pas contenir d'ISO. On décoche *Ajouter le stockage* pour pouvoir déclarer un seul stockage `isos` valable pour les deux nœuds.
 
### 2.2 Second sous-réseau
La solution prévue (un **VLAN 281** dans pfSense) n'a pas fonctionné : le client n'apparaissait pas dans la table ARP de pfSense, alors qu'avec le tag 280 il joignait sa passerelle. Le réseau *stuVmNet* de l'EPHEC ne transporte donc que le VLAN 280.
 
**Solution retenue :** *pfSense → Firewall → Virtual IPs → Add* : type *IP Alias*, interface *OPT2*, adresse `10.28.1.254/24`. pfSense devient ainsi la passerelle des deux sous-réseaux et route le trafic entre eux. La règle *pass any* existante sur OPT2 suffit.
 
> **Limite :** la séparation n'existe qu'en couche 3. En production, chaque sous-réseau aurait son propre VLAN.
 
### 2.3 VM Windows
1. *Créer une VM* avec les réglages du tableau de la section 1. Cocher *Ajouter un périphérique pour les pilotes VirtIO*.
2. Démarrer et appuyer sur une touche au message *Press any key*. Choisir *Desktop Experience*.
3. Aucun disque n'apparaît : *Load driver* → `D:\vioscsi\2k25\amd64`, car Windows n'a pas de pilote VirtIO.
4. Après l'installation, lancer `virtio-win-guest-tools.exe` (pilote réseau + agent QEMU).
### 2.4 Contrôleur de domaine
```powershell
Set-TimeZone -Id "Romance Standard Time"
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.28.0.10 -PrefixLength 24 -DefaultGateway 10.28.0.254
Rename-Computer -NewName dc2801 -Restart        # nom et IP fixes AVANT la promotion
Install-WindowsFeature AD-Domain-Services,DNS,DHCP,FS-FileServer -IncludeManagementTools
Install-ADDSForest -DomainName groupe28.lab -DomainNetbiosName GROUPE28 -InstallDns
# après le redémarrage :
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 127.0.0.1
Add-DnsServerForwarder -IPAddress 10.28.0.254   # résolution des noms Internet
dcdiag ; dcdiag /test:DNS                       # tous les tests doivent être "passed"
```
Pour le DHCP : *Server Manager → drapeau → Complete DHCP configuration*, qui autorise le serveur dans l'AD.
 
![Figure 2](images/fig02-dcdiag.png)
*Figure 2 – `dcdiag /test:DNS` : le DC et le domaine passent les tests.*
 
### 2.5 Annuaire (ADUC)
*Tools → Active Directory Users and Computers* :
1. Créer les OU `OU-Users`, `OU-Groups` et `OU-Computers`.
2. Créer l'utilisateur dans `OU-Users` et le groupe `students` (Global, Security) dans `OU-Groups`.
3. Ajouter l'utilisateur au groupe : clic droit → *Add to a group*.
> Les noms `users` et `Computers` sont refusés (*name already in use*), car des conteneurs par défaut portent déjà ces noms à la racine. Ces conteneurs ne sont pas de vraies OU : on ne peut pas y lier de GPO.
 
![Figure 3](images/fig03-aduc.png)
*Figure 3 – Les OU et les membres du groupe `students`.*
 
### 2.6 Poste client
```powershell
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.28.1.10 -PrefixLength 24 -DefaultGateway 10.28.1.254
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.28.0.10   # le DNS DOIT être le DC
nslookup groupe28.lab                                    # doit répondre 10.28.0.10
Add-Computer -DomainName groupe28.lab -Credential administrator@groupe28.lab -Restart
Rename-Computer -NewName cli2801 -DomainCredential administrator@groupe28.lab -Restart
```
Ensuite, dans ADUC : déplacer **CLI2801** du conteneur `Computers` vers `OU-Computers`, sinon sa GPO ne s'applique pas. Se connecter avec `<login>` et vérifier avec `whoami`.
 
### 2.7 GPO (*Tools → Group Policy Management*)
- **Mots de passe** : *Default Domain Policy → Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Password Policy*. Ces paramètres doivent être dans une GPO liée au domaine pour s'appliquer aux comptes de domaine.
- **NTP** : GPO sur *Domain Controllers* → *Admin Templates → System → Windows Time Service → Time Providers* : *Configure NTP Client* (`be.pool.ntp.org,0x9`, type NTP), *Enable NTP Client*, *Enable NTP Server*. Vérifier avec `w32tm /query /source`. Le DC, qui est **PDC Emulator**, est la référence de temps du domaine.
- **RDP** : GPO sur *OU-Computers*, avec trois réglages :
  1. *Remote Desktop Session Host → Connections → Allow users to connect remotely* = Enabled ;
  2. pare-feu : règle prédéfinie *Remote Desktop* ;
  3. *Preferences → Local Users and Groups* : ajouter `students` au groupe *Remote Desktop Users (built-in)*.
**Vérification** : sur le client, `gpupdate /force` puis `gpresult /r /scope computer`. Depuis le DC, `mstsc` → `cli2801.groupe28.lab` avec le compte étudiant : la connexion réussit.
 
![Figure 4](images/fig04-rdp.png)
*Figure 4 – Connexion RDP réussie avec un membre de `students`.*
 
---
 
## 3. Dépannage
 
| Problème | Solution |
|---|---|
| Liste d'ISO vide | Le stockage `isos` est local à chaque nœud : télécharger les ISO sur ce nœud |
| Menu UEFI *Select boot device* | Choisir le DVD-ROM QM00003, puis appuyer plusieurs fois sur Entrée |
| Pas de disque ou pas de réseau sous Windows | Pilote `vioscsi`, puis `virtio-win-guest-tools.exe` |
| Jonction : *directory service is busy* | Joindre le domaine, redémarrer, puis renommer séparément |
| Échec de la jonction (Kerberos) | Écart d'heure client/DC > 5 min : corriger avec `Set-Date` |
| `ping` du DC échoue | ICMP bloqué par le pare-feu Windows : tester avec `nslookup` |
| `\` ou `@` impossibles à taper dans noVNC | Utiliser l'UPN, ou Ctrl+Alt+é (`@`) |
| Impossible de redémarrer le client | Session ouverte par un non-admin : redémarrer depuis Proxmox |
 
---
 
## 4. Questions
 
**1. FSMO** (*Flexible Single Master Operations*, ou « maîtres d'opérations ») : l'AD est multi-maître, mais certaines opérations doivent rester uniques et sont confiées à un seul DC. Il y a cinq rôles :
- pour la forêt : **Schema Master** et **Domain Naming Master** ;
- pour chaque domaine : **RID Master** (blocs de RID pour les SID), **PDC Emulator** (mots de passe, GPO, heure) et **Infrastructure Master** (références entre domaines).
Commande pour les voir : `netdom query fsmo`.
 
**2. GPO** (*Group Policy Object*) : un ensemble de paramètres (sécurité, logiciels, scripts…) liés à un site, au domaine ou à une OU, et appliqués automatiquement aux ordinateurs et aux utilisateurs. L'ordre d'application est Local → Site → Domaine → OU. Les GPO permettent une configuration centralisée et uniforme du parc.
 
**3. Groupes** : un groupe de **sécurité** reçoit des permissions ; un groupe de **distribution** ne sert qu'aux listes d'e-mails. Portées :
- **Domain Local** : membres de toute la forêt, droits dans son domaine uniquement ;
- **Global** : membres de son domaine, droits dans toute la forêt ;
- **Universal** : membres et droits dans toute la forêt, mais répliqué dans le Global Catalog.
Bonne pratique AGDLP : les comptes vont dans des groupes Globaux, qui vont dans des groupes Domain Local, qui reçoivent les Permissions.
 