# Labo 4 – Les rôles FSMO d'Active Directory · Groupe 28
 
**Auteurs :** <br> Daniel GUIMARAES <br> Emiliens HENSKENS <br> **Rédigé le :** 29–30/11/2026
 
**Objectif :** ajouter un deuxième contrôleur de domaine et un deuxième domaine à la forêt, observer ce qui se passe quand chaque détenteur de rôle FSMO est indisponible, puis transférer des rôles FSMO d'un contrôleur de domaine à un autre.
 
---
 
## 1. État actuel de l'infrastructure
 
```mermaid
flowchart LR
    FW["pfSense fwns2801<br/>VLAN 280 : 10.28.0.254<br/>+ alias 10.28.1.254"]
    subgraph FOREST["Forêt groupe28.lab"]
        subgraph ROOT["Domaine groupe28.lab"]
            DC1["dc2801 · 10.28.0.10<br/>(VM 102, hyps2801)<br/>Schema, Domain Naming, Infrastructure"]
            DC2["dc2802 · 10.28.1.10<br/>(VM 103, hyps2802)<br/>PDC, RID"]
        end
        subgraph CHILD["Domaine enfant sub.groupe28.lab"]
            DC3["dc2803 · 10.28.0.11<br/>(VM 104, hyps2801)<br/>PDC, RID, Infrastructure"]
        end
    end
    FW --- DC1
    FW --- DC2
    FW --- DC3
```
*Figure 1 – Schéma logique de la partie Active Directory de l'infrastructure après le labo 4.*
 
### 1.1 Adressage et machines virtuelles
 
| Sous-réseau | VLAN | Passerelle | Machines |
|---|---|---|---|
| SERVEURS 10.28.0.0/24 | 280 | 10.28.0.254 | dc2801 (10.28.0.10), dc2803 (10.28.0.11), Debian (10.28.0.50) |
| CLIENTS 10.28.1.0/24 | 280 | 10.28.1.254 (IP alias) | dc2802 (10.28.1.10) |
 
| VM | Nœud | Rôle | Serveurs DNS (côté client) |
|---|---|---|---|
| 102 dc2801 | hyps2801 | DC de `groupe28.lab`, Global Catalog, DNS | 10.28.1.10, 127.0.0.1 |
| 103 dc2802 *(ancien client cli2801)* | hyps2802 | DC de `groupe28.lab`, Global Catalog, DNS | 10.28.0.10, 127.0.0.1 |
| 104 dc2803 *(nouvelle)* | hyps2801 | DC de `sub.groupe28.lab`, Global Catalog, DNS | 10.28.1.10, 10.28.0.10 |
 
Les trois VM utilisent Windows Server 2025 Eval (Desktop Experience), q35, UEFI, TPM 2.0, 2 vCPU, 4 Go de RAM, un disque de 50 Go sur `san-28` et une carte réseau VirtIO sur le pont `vmnets` avec l'étiquette 280. Le presse-papiers noVNC est activé (*Matériel → Affichage → Presse-papiers : VNC*).
 
### 1.2 Active Directory
 
| Élément | Valeur |
|---|---|
| Forêt | `groupe28.lab` |
| Domaines | `groupe28.lab` (NetBIOS `GROUPE28`) et son enfant `sub.groupe28.lab` (NetBIOS `SUB`) |
| Contrôleurs de domaine | dc2801, dc2802 (`groupe28.lab`), dc2803 (`sub.groupe28.lab`). Tous sont Global Catalog |
| Approbation | Approbation parent-enfant automatique, bidirectionnelle et transitive |
| Objets de test | `rid1`…`rid10` (OU-Users), groupe domaine local `G28-DL-Test` (OU-Groups) contenant `crossuser-moved` de `sub.groupe28.lab` (OU-Moved) |
 
### 1.3 Rôles FSMO (état final)
 
| Rôle | Portée | Détenteur |
|---|---|---|
| Schema Master | Forêt | dc2801.groupe28.lab |
| Domain Naming Master | Forêt | dc2801.groupe28.lab |
| PDC Emulator | `groupe28.lab` | **dc2802**.groupe28.lab *(transféré)* |
| RID Master | `groupe28.lab` | **dc2802**.groupe28.lab *(transféré)* |
| Infrastructure Master | `groupe28.lab` | dc2801.groupe28.lab |
| PDC, RID, Infrastructure | `sub.groupe28.lab` | dc2803.sub.groupe28.lab |
 
---
 
## 2. Procédure – Ajouter un deuxième contrôleur de domaine (dc2802)
 
Le poste client `cli2801` a été réutilisé, comme l'autorise l'énoncé.
 
Sur cli2801, connecté en administrateur du domaine, dans un PowerShell administrateur :
```powershell
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.28.0.10,127.0.0.1
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Rename-Computer -NewName dc2802 -Restart
```
Le renommage se fait **avant** la promotion, parce que renommer un DC est beaucoup plus compliqué.
 
```powershell
Install-ADDSDomainController -DomainName groupe28.lab -InstallDns -Credential (Get-Credential GROUPE28\administrator)
```
- **Pourquoi `-Credential` ?** Sans ce paramètre, la promotion échoue avec *« Verification of user credential permissions failed »*, par exemple quand la session utilise le compte Administrator local.
- **Mot de passe DSRM :** la promotion le vérifie avec la politique de mots de passe du domaine (12 caractères minimum depuis le labo 3). Un mot de passe plus court est refusé avec *« does not meet the minimum password length requirement »*. Le mot de passe DSRM est conservé hors ligne.
- L'avertissement sur la délégation DNS est normal : il n'existe pas de zone DNS parente au-dessus de `.lab`.
**Vérification** (après le redémarrage automatique, connecté en `GROUPE28\administrator` ; un DC n'a plus de comptes locaux) :
```powershell
Get-ADDomainController -Filter * | Select Name, IPv4Address, IsGlobalCatalog
repadmin /replsummary
Get-SmbShare        # NETLOGON et SYSVOL doivent être présents
```
![Vérification de dc2802](images/fig02-dc2802-ok.png)
*Figure 2 – Deux DC, tous deux Global Catalog, 0 échec de réplication, NETLOGON et SYSVOL partagés.*
 
---
 
## 3. Procédure – Ajouter un domaine enfant (dc2803)
 
1. Créer la VM 104 comme les autres DC. **Tous les disques doivent être sur `san-28`.** Le stockage `isos` n'a qu'environ 9 Go libres. Un disque de 50 Go créé dessus le remplit pendant l'installation de Windows, et Proxmox met la VM en pause avec le statut **io-error**.
2. Installer Windows Server 2025 (*Load driver* → `vioscsi\2k25\amd64`), puis `virtio-win-guest-tools.exe`.
3. Réseau et rôle (la machine n'est **pas** jointe au domaine) :
```powershell
Rename-Computer -NewName dc2803
Set-TimeZone -Id "Romance Standard Time"
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 10.28.0.11 -PrefixLength 24 -DefaultGateway 10.28.0.254
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 10.28.1.10,10.28.0.10
Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools
Restart-Computer
```
4. Promotion. Le compte doit utiliser le **nom DNS complet** du domaine parent (`groupe28.lab\administrator`), parce qu'une machine en groupe de travail ne connaît pas le nom NetBIOS `GROUPE28` :
```powershell
Install-ADDSDomain -NewDomainName sub -ParentDomainName groupe28.lab -DomainType ChildDomain -InstallDns -CreateDnsDelegation -Credential (Get-Credential groupe28.lab\administrator)
```
5. Après le redémarrage, se connecter en `SUB\Administrator`, avec l'ancien mot de passe de l'administrateur local.
![FSMO du domaine enfant](images/fig03-child-domain-fsmo.png)
*Figure 3 – `netdom query fsmo` sur dc2803 : le domaine enfant a ses propres rôles de domaine, alors que les rôles de forêt restent sur dc2801.*
 
---
 
## 4. Observations – détenteur d'un rôle FSMO indisponible
 
**Méthode :** avant chaque test, `netdom query fsmo` montrait que **dc2801** détenait les cinq rôles de `groupe28.lab`. dc2801 a été arrêté proprement depuis Proxmox (*Arrêter*), et l'arrêt a été vérifié dans l'*Historique des tâches* de la VM. Les tests ont ensuite été réalisés depuis dc2802 ou dc2803. dc2801 a été rallumé après chaque test, et la réplication vérifiée avec `repadmin /replsummary`.
 
![FSMO avant les tests](images/fig04-fsmo-before.png)
*Figure 4 – État initial : dc2801 détient les cinq rôles.*
 
### 4.1 Schema Master
 
**Actions :** sur dc2802, ADSI Edit → *Connect to → Schema* → sur `CN=Schema,CN=Configuration,DC=groupe28,DC=lab` : *New → Object → attributeSchema* avec `cn = g28TestAttr`, `attributeID = 1.2.840.113556.1.8000.2554.28.1` (branche d'OID de test de Microsoft), `attributeSyntax = 2.5.5.12`, `oMSyntax = 64` (chaîne Unicode), `isSingleValued = TRUE`.
 
**Observation :** `dcdiag /test:fsmocheck` échoue (*« The server holding the PDC role is down »*). Le test s'arrête au premier rôle injoignable, et ici dc2801 les détient tous. La création de l'attribut échoue avec **0x202b – « A referral was returned from the server »**. Ce renvoi (*referral*) pointe vers `f3539520-…._msdcs.groupe28.lab`, qui est le GUID DSA de DC2801.
 
![Erreur de schéma](images/fig05-schema-error.png)
*Figure 5 – dc2802 renvoie l'écriture du schéma vers le Schema Master, qui est injoignable.*
 
**Pourquoi ?** Le schéma est répliqué sur tous les DC, mais **un seul DC de la forêt** peut le modifier. Les autres DC lui renvoient les écritures. Tant que le Schema Master est indisponible, impossible d'étendre le schéma (installation d'Exchange, montée du niveau fonctionnel…). L'authentification, la gestion des comptes et les GPO continuent de fonctionner.
 
### 4.2 Domain Naming Master
 
**Actions :**
1. Sur dc2802, *Active Directory Domains and Trusts → Operations Master*.
2. `Add-DnsServerDirectoryPartition -Name "test.groupe28.lab"`
> Remarque : le domaine enfant `sub.groupe28.lab` a été créé alors que le Domain Naming Master était **en ligne** : la création a donc réussi. Pour démontrer l'échec sans quatrième VM, nous avons utilisé une autre opération qui dépend du même rôle : la création d'une partition d'annuaire d'application.
 
**Observation :** la console indique *« The current operations master is offline. The role cannot be transferred. »*, et le bouton *Change* est grisé. La création de la partition échoue avec **WIN32 9906** (`DNS_ERROR_DP_FSMO_ERROR`, confirmé avec `certutil -error 9906`).
 
![Domain Naming Master hors ligne](images/fig06-dnm-offline.png)
![Erreur de partition](images/fig07-dnm-partition-error.png)
*Figures 6 et 7 – Détenteur du rôle hors ligne ; la création d'une partition d'annuaire échoue.*
 
**Pourquoi ?** Ajouter ou supprimer un domaine ou une partition d'annuaire modifie le conteneur *Partitions* de la configuration de la forêt. Un seul DC peut le faire, ce qui garantit que chaque nom reste unique. Sans lui, aucun domaine ne peut être ajouté à la forêt ni en être retiré.
 
### 4.3 RID Master
 
**Actions :** `dcdiag /test:ridmanager /v` sur dc2802 (avant), puis création de 10 utilisateurs (`rid1`…`rid10`) sur dc2802 avec dc2801 éteint :
```powershell
1..10 | ForEach-Object { New-ADUser -Name "rid$_" -Path "OU=OU-Users,DC=groupe28,DC=lab" -AccountPassword (ConvertTo-SecureString "<mot de passe>" -AsPlainText -Force) -Enabled $true }
Get-ADUser -Filter 'Name -like "rid*"' | Select Name, SID
```
 
**Observation :** avant le test, dc2802 disposait du bloc **1600–2099** (500 RID), avec `rIDNextRID = 1600`. Les **10 utilisateurs ont été créés sans erreur**, avec des SID se terminant par **1601 à 1610**. Ensuite, `dcdiag /test:ridmanager` **échoue**, parce que le RID Master ne peut plus être contacté.
 
![RID avant](images/fig08-rid-before.png)
![Utilisateurs RID](images/fig09-rid-users.png)
![RID après](images/fig10-rid-after.png)
*Figures 8 à 10 – Bloc de RID de dc2802, utilisateurs créés pendant la panne, diagnostic en échec.*
 
**Pourquoi ?** Un SID est composé du SID du domaine et d'un RID. Chaque DC reçoit à l'avance du RID Master un **bloc de 500 RID** et peut créer des objets seul jusqu'à ce que ce bloc soit épuisé. La panne n'est donc **pas visible tout de suite**. Une fois son bloc épuisé, un DC ne peut plus créer d'utilisateurs, de groupes ni d'ordinateurs.
 
### 4.4 PDC Emulator
 
**Actions (dc2801 éteint, sur dc2802) :**
```powershell
Set-ADAccountPassword rid1 -Reset -NewPassword (ConvertTo-SecureString "<mot de passe>" -AsPlainText -Force)
repadmin /showobjmeta DC2802 "CN=rid1,OU=OU-Users,DC=groupe28,DC=lab" | findstr /i "pwd"
w32tm /query /source
```
Ouverture de la console Group Policy Management. Puis, après le redémarrage de dc2801 :
```powershell
repadmin /syncall DC2802 /Aed
repadmin /syncall DC2801 /Aed
repadmin /showobjmeta DC2801 "CN=rid1,OU=OU-Users,DC=groupe28,DC=lab" | findstr /i "pwd"
```
 
**Observations :**
- Le changement de mot de passe **réussit** sur dc2802 (`unicodePwd` version 3, USN d'origine 12670, 03:55:07, DC d'origine : DC2802).
- La console **GPMC** n'arrive pas à joindre *« the domain controller with the Operations Master token for the PDC emulator »* et demande de choisir un autre DC.
- **L'heure :** dc2802 continue de se synchroniser sur `be.pool.ntp.org`, parce que la GPO-NTP du labo 3 est liée à l'OU *Domain Controllers* et s'applique donc à tous les DC.
- Après le retour de dc2801, le changement a été répliqué : sur DC2801, on retrouve la même version 3, le même USN d'origine et DC2802 comme DC d'origine.
![Changement de mot de passe](images/fig11-pdc-password.png)
![GPMC](images/fig12-pdc-gpmc.png)
![Réplication](images/fig13-pdc-replicated.png)
*Figures 11 à 13 – Changement de mot de passe sans PDC, avertissement de la GPMC, propagation après la panne.*
 
**Pourquoi ?** Les changements de mot de passe sont envoyés en priorité au PDC Emulator. Quand une authentification échoue, les autres DC revérifient le mot de passe auprès du PDC avant de la refuser. Sans PDC, un utilisateur qui vient de changer son mot de passe peut être refusé par un DC qui n'a pas encore reçu la réplication. Le verrouillage des comptes n'est plus centralisé, l'édition des GPO perd son DC de référence, et le domaine perd sa source de temps : au-delà de 5 minutes d'écart, Kerberos refuse l'authentification.
*Amélioration :* la GPO-NTP devrait cibler uniquement le PDC Emulator (par exemple avec un filtre WMI), pour que la hiérarchie de temps suive le rôle.
 
### 4.5 Infrastructure Master
 
Déplacer un objet **entre deux domaines** n'est pas possible avec les outils natifs (ADUC) : il faut un outil de migration comme ADMT. Le test a donc porté sur ce que l'Infrastructure Master gère réellement : les **références vers des objets d'un autre domaine**.
 
**Actions :**
1. dc2801 allumé : création de l'utilisateur `crossuser` dans `sub.groupe28.lab`, et du groupe domaine local `G28-DL-Test` dans `groupe28.lab`, avec `crossuser` comme membre. La portée *domaine local* est la seule qui accepte des membres d'un autre domaine.
2. Arrêt de dc2801, l'Infrastructure Master de `groupe28.lab`.
3. Sur dc2803 : `crossuser` déplacé dans `OU-Moved` et renommé `crossuser-moved`.
4. Sur dc2802 : réplication de la partition `sub`, puis vérification de l'attribut `member` :
```powershell
repadmin /replicate DC2802 dc2803.sub.groupe28.lab "DC=sub,DC=groupe28,DC=lab" /readonly
Get-ADGroup G28-DL-Test -Properties member | Select -ExpandProperty member
```
   Puis dans ADSI Edit (*Default naming context* sur dc2802 → `OU=OU-Groups` → `CN=G28-DL-Test` → *member*).
 
**Observation :** après la réplication, l'attribut `member` affiche le nouveau DN `CN=crossuser-moved,OU=OU-Moved,DC=sub,DC=groupe28,DC=lab`, **sans l'Infrastructure Master**. ADSI Edit a d'abord affiché l'ancien DN parce que la console avait été ouverte avant le changement. Après une actualisation (F5), il affiche la nouvelle valeur.
 
![ADSI Edit](images/fig14-im-adsiedit.png)
*Figure 14 – La référence entre domaines est à jour alors que l'Infrastructure Master est éteint.*
 
**Pourquoi ?** L'Infrastructure Master met à jour les *objets fantômes* (*phantoms*) : ce sont les références qu'un DC garde vers des objets d'un autre domaine qu'il ne stocke pas. Ici, **tous les DC sont Global Catalog** : dc2802 stocke donc une copie de tous les objets de la forêt et met la référence à jour lui-même. L'Infrastructure Master n'a aucun travail à faire. Sa panne n'a de conséquence que si certains DC **ne sont pas** Global Catalog. Les références vers des objets déplacés ou renommés restent alors obsolètes (mauvais noms dans les membres des groupes) jusqu'à son retour.
 
### 4.6 Synthèse
 
| Rôle | Effet de la panne dans nos tests | Visible tout de suite ? |
|---|---|---|
| Schema Master | Impossible d'étendre le schéma (0x202b) | Seulement lors d'une extension du schéma |
| Domain Naming Master | Impossible d'ajouter ou de supprimer des domaines et des partitions (9906) | Seulement pour ces opérations |
| RID Master | Les utilisateurs sont encore créés grâce au bloc local, mais `dcdiag` échoue | Non, seulement quand le bloc est épuisé |
| PDC Emulator | Le changement de mot de passe fonctionne localement, la GPMC perd son DC de référence | En partie |
| Infrastructure Master | Aucun effet (tous les DC sont Global Catalog) | Non |
 
---
 
## 5. Failover – transfert de rôles vers dc2802
 
Le **RID Master** et le **PDC Emulator** de `groupe28.lab` ont été transférés de dc2801 vers dc2802, les deux DC étant en ligne :
- RID Master avec la console graphique : ADUC sur dc2802 → clic droit sur `groupe28.lab` → *Operations Masters* → onglet *RID* → *Change* → *Yes* ;
- PDC Emulator avec PowerShell : `Move-ADDirectoryServerOperationMasterRole -Identity DC2802 -OperationMasterRole PDCEmulator`.
![Transfert du RID](images/fig15-transfer-rid.png)
![netdom après](images/fig16-fsmo-after.png)
*Figures 15 et 16 – Transfert du RID dans ADUC, et `netdom query fsmo` après le transfert.*
 
---
 
## 6. Procédure – Transférer des rôles FSMO d'un contrôleur de domaine à un autre
 
### 6.1 Prérequis
- Les rôles de domaine (PDC, RID, Infrastructure) ne peuvent aller que sur un DC du **même domaine**. Les rôles de forêt (Schema, Domain Naming) peuvent aller sur n'importe quel DC de la forêt.
- Droits : *Domain Admins* pour les rôles de domaine, *Enterprise Admins* pour le Domain Naming, *Schema Admins* pour le Schema.
- Les deux DC doivent être en bon état et se répliquer :
```powershell
dcdiag /q
repadmin /replsummary      # 0 échec
netdom query fsmo          # détenteurs actuels
```
 
### 6.2 Transfert (les deux DC en ligne)
 
**Consoles graphiques**, ouvertes **sur le DC cible** ou connectées à lui :
 
| Rôle | Console | Chemin |
|---|---|---|
| RID, PDC, Infrastructure | Active Directory Users and Computers | clic droit sur le domaine → *Operations Masters* → onglet → *Change* |
| Domain Naming | Active Directory Domains and Trusts | clic droit sur la racine → *Operations Master* → *Change* |
| Schema | Active Directory Schema (d'abord `regsvr32 schmmgmt.dll`, puis ajouter le composant dans `mmc`) | clic droit → *Operations Master* → *Change* |
 
**PowerShell** (un ou plusieurs rôles à la fois) :
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity <DCcible> -OperationMasterRole PDCEmulator, RIDMaster, InfrastructureMaster, SchemaMaster, DomainNamingMaster
```
 
**ntdsutil :**
```
ntdsutil
roles
connections
connect to server <DCcible>
q
transfer pdc
transfer rid master
transfer infrastructure master
transfer naming master
transfer schema master
q
q
```
 
### 6.3 Vérification et suivi
1. `netdom query fsmo` affiche le nouveau détenteur ; `repadmin /replsummary` affiche 0 échec.
2. **Après le transfert du PDC Emulator**, configurer le nouveau PDC comme source de temps, et l'ancien comme simple membre de la hiérarchie du domaine :
```powershell
# nouveau PDC
w32tm /config /manualpeerlist:"be.pool.ntp.org" /syncfromflags:manual /reliable:yes /update
# ancien PDC
w32tm /config /syncfromflags:domhier /reliable:no /update
```
3. Mettre à jour la documentation (tableau FSMO de la section 1.3).
### 6.4 Saisie (seulement si le détenteur est définitivement perdu)
Si le détenteur ne reviendra **jamais** (panne matérielle, pas de sauvegarde), le rôle est **saisi** (*seize*) :
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity <DCcible> -OperationMasterRole <Rôle> -Force
```
ou `seize <rôle>` dans ntdsutil. L'ancien DC ne doit **jamais** être reconnecté au réseau. Il est réinstallé, et ses métadonnées sont supprimées (*AD Users and Computers → Domain Controllers → Delete*, ou `ntdsutil metadata cleanup`). Sinon, deux DC détiendraient le même rôle, ce qui corromprait l'annuaire (RID en double, modifications du schéma en conflit).
 
---
 
## 7. Dépannage
 
| Problème | Cause | Solution |
|---|---|---|
| *Verification of user credential permissions failed* | Aucun compte du domaine fourni à la promotion | Ajouter `-Credential (Get-Credential GROUPE28\administrator)` |
| *You must supply a DNS resolvable domain name* | Machine en groupe de travail, nom NetBIOS `GROUPE28` inconnu | Utiliser `groupe28.lab\administrator` |
| Mot de passe DSRM refusé | Plus court que le minimum de la politique du domaine | Mot de passe plus long |
| `repadmin` : erreur 1908 sur la seule partition Schema | Réplication tentée pendant le redémarrage qui suit la promotion, jamais relancée | `repadmin /replicate DC2802 DC2801 "CN=Schema,CN=Configuration,DC=groupe28,DC=lab"` |
| Erreurs 1722 / 8524 après le redémarrage d'un DC | DC pas encore enregistrés ou trouvés dans le DNS | Chaque DC pointe d'abord vers son partenaire, puis vers lui-même ; `ipconfig /registerdns`, `Restart-Service netlogon`, `repadmin /syncall <DC> /Aed` |
| Statut de la VM **io-error** pendant l'installation | Disque créé sur le stockage `isos`, qui s'est rempli | Supprimer le disque, le recréer sur `san-28`, ajouter `scsi0` à l'ordre d'amorçage |
| Impossible de taper `\`, `@` ou `[` dans la console noVNC | AltGr mal transmis | Clavier visuel (`osk`), ou presse-papiers noVNC (*Affichage → Presse-papiers : VNC* + agent SPICE de virtio-win-guest-tools, puis arrêt et démarrage complets) |
 
---
 
## 8. Questions
 
**1. Quels sont les impacts de la panne de chaque rôle FSMO ?**
 
- **Schema Master** (forêt) : le schéma ne peut plus être modifié. Impossible de l'étendre (Exchange, nouvelles versions de Windows Server, montée du niveau fonctionnel). L'utilisation quotidienne n'est pas touchée.
- **Domain Naming Master** (forêt) : impossible d'ajouter, de supprimer ou de renommer des domaines et des partitions d'application. L'utilisation quotidienne n'est pas touchée.
- **RID Master** (domaine) : les DC ne peuvent plus obtenir de nouveaux blocs de RID. La création d'objets continue jusqu'à ce qu'un DC ait utilisé ses 500 RID ; ensuite, la création d'utilisateurs, de groupes et d'ordinateurs échoue sur ce DC.
- **PDC Emulator** (domaine) : c'est celui dont l'impact est le plus visible.
  - Les changements de mot de passe récents peuvent être refusés sur les autres DC.
  - Le verrouillage des comptes n'est plus centralisé.
  - L'édition des GPO perd son DC de référence.
  - La source de temps du domaine disparaît : les horloges dérivent et Kerberos échoue au-delà de 5 minutes d'écart.
  - Les anciens clients et certaines applications qui ont besoin du PDC ne fonctionnent plus.
- **Infrastructure Master** (domaine) : les références vers des objets d'autres domaines ne sont plus mises à jour (mauvais noms dans les membres des groupes). Aucun impact quand tous les DC sont Global Catalog, ou dans une forêt à un seul domaine.
**2. Quelles stratégies mettre en place pour limiter ces impacts dans une organisation ?**
 
- **Redondance :** au moins deux DC par domaine, tous Global Catalog, sur des hôtes ou des sites différents, pour pouvoir déplacer rapidement un rôle vers un DC en bon état.
- **Répartition des rôles :**
  - garder les deux rôles de forêt ensemble, sur un DC bien protégé du domaine racine ;
  - placer le PDC Emulator sur le DC le plus fiable et le mieux connecté ;
  - garder PDC et RID ensemble.
- **Supervision :** vérifier régulièrement les DC (`dcdiag`, `repadmin /replsummary`, journaux d'événements, ou un outil de supervision), pour détecter la panne d'un détenteur de rôle avant que son absence ne se fasse sentir.
- **Sauvegardes :** sauvegardes régulières de l'état système (*System State*) des DC. Sur Proxmox, garder le VM Generation ID (`vmgenid`) pour éviter un « USN rollback » si on restaure un instantané de DC.
- **Procédures documentées :** procédures de transfert et de saisie documentées et testées (section 6), et mots de passe DSRM conservés en sécurité, hors ligne.
- **Configuration du temps :** une configuration NTP qui suit le rôle PDC (GPO avec filtre WMI), pour qu'un déplacement du rôle ne casse pas la synchronisation de l'heure.
 