# Synthèse SNMP – Labo 5 · Groupe 28
 
**Auteurs :** Daniel GUIMARAES · Emiliens HENSKENS · **Rédigé le :** 07/12/2026
 
Retour à la [documentation de l'infrastructure](https://github.com/danigmrs/Admin3group28/wiki/Labo-5-Supervision-SNMP-(fran%C3%A7ais)).
 
---
 
## 1. OID et MIB
 
Toutes les infos d'un équipement SNMP sont rangées dans un grand arbre, le même pour tous les appareils. Un OID est l'adresse en chiffres d'une info dans cet arbre. Par exemple, `1.3.6.1.2.1.1.5.0` correspond au nom de la machine, et le « .0 » à la fin veut dire qu'il n'y a qu'une seule valeur.
 
Une MIB est un fichier qui donne des noms lisibles à ces chiffres. Grâce à elle, on peut écrire « sysName » au lieu d'une longue suite de chiffres.
 
Dans notre labo, les MIB n'étaient pas installées sur nms2801. `snmpwalk … system` ne marchait donc pas, mais la version en chiffres fonctionnait et renvoyait « hyps2801 ». Conclusion : l'agent ne connaît que les chiffres, et la MIB sert seulement à l'humain.
 
## 2. La community (v1 et v2c)
 
En v1 et v2c, la « sécurité » repose sur une community, une sorte de mot de passe partagé. Elle peut être en lecture seule (ro) ou en lecture-écriture (rw).
 
Le problème, c'est qu'elle passe en clair. Dans Wireshark, on voyait directement « Grp28Com » dans le paquet 1, et la réponse « hyps2801 » dans le paquet 2. Il suffit d'intercepter un seul paquet pour pouvoir interroger l'équipement.
 
![Paquet 1 : community en clair](images/fig05-wireshark-avant.png)
*Figure 1 – Capture des 7 paquets SNMP. Le paquet 1 (requête v2c) est sélectionné : la community « Grp28Com » apparaît en clair dans le panneau hexadécimal, à droite.*
 
Pour limiter le risque, on a mis une community en lecture seule, autorisée seulement depuis LibreNMS (10.28.0.20). Au début, ça a bloqué nos tests parce que la VM utilisait encore son ancienne IP (10.28.0.56). Ça protège un peu, mais pas complètement, car une IP peut être falsifiée.
 
## 3. SNMPv3
 
La v3 remplace la community par des utilisateurs avec mot de passe (USM). Elle apporte trois choses :
 
- authentification : chaque message est signé, donc on sait qui l'envoie et qu'il n'a pas été modifié ;
- chiffrement : le contenu est illisible pour les autres ;
- anti-rejeu : un vieux message copié et renvoyé est refusé.
 
Le VACM permet en plus de choisir quelles parties de l'arbre chaque utilisateur peut voir.
 
Il existe 3 niveaux : noAuthNoPriv, authNoPriv et authPriv. On a pris authPriv (SHA + AES) pour l'utilisateur librenms.
 
Dans la capture, le manager demande d'abord l'engineID de l'agent (paquets 3 et 4), parce que les clés sont calculées à partir de cet identifiant. Ensuite, dans les paquets 5 et 6, on voit le nom d'utilisateur, mais le contenu est chiffré (encryptedPDU). Quand on donne les mots de passe à Wireshark, tout redevient lisible. Ça prouve que seul quelqu'un qui connaît les secrets peut lire les échanges.
 
![Avant déchiffrement](images/fig05-wireshark-avant.png)
*Figure 2 – Avant déchiffrement : les paquets 5 et 6 n'affichent que « encryptedPDU: privKey Unknown ».*
 
![Après déchiffrement](images/fig06-wireshark-apres.png)
*Figure 3 – Après avoir donné l'utilisateur et ses mots de passe à Wireshark : les paquets 5 et 6 redeviennent lisibles (get-request / get-response 1.3.6.1.2.1.1.5.0).*
 
## 4. Les traps
 
Normalement, c'est le manager qui interroge l'agent régulièrement : c'est le polling (port UDP 161, toutes les 5 minutes avec LibreNMS). Avec une trap, c'est l'inverse : l'agent prévient lui-même le manager quand un événement se produit (port UDP 162).
 
Une trap n'est pas confirmée, donc elle peut se perdre. C'est pour ça que l'inform existe : le manager doit répondre, sinon l'agent renvoie le message. En pratique, on utilise les deux : le polling pour les graphes, les traps pour être alerté tout de suite.
 
Dans le labo, on a ajouté `trap2sink 10.28.0.20 Grp28Com` puis redémarré le service. L'agent a envoyé une trap coldStart (paquet 7), ce qui veut dire « je viens de démarrer ». Aucune réponse n'a suivi, ce qui confirme qu'une trap n'est pas acquittée.
 
*Figure 4 – Paquet 7 : la trap coldStart envoyée vers le port 162 (visible en dernière ligne des figures 2 et 3).*
 
---
 
## Bibliographie
 
- Harrington, D., Presuhn, R., Wijnen, B. (2002). *RFC 3411 – An Architecture for Describing SNMP Management Frameworks*. IETF. https://www.rfc-editor.org/rfc/rfc3411
- Blumenthal, U., Wijnen, B. (2002). *RFC 3414 – User-based Security Model (USM) for SNMPv3*. IETF. https://www.rfc-editor.org/rfc/rfc3414
- Wijnen, B., Presuhn, R., McCloghrie, K. (2002). *RFC 3415 – View-based Access Control Model (VACM) for SNMP*. IETF. https://www.rfc-editor.org/rfc/rfc3415
- Presuhn, R. (2002). *RFC 3416 – Version 2 of the Protocol Operations for SNMP*. IETF. https://www.rfc-editor.org/rfc/rfc3416
- McCloghrie, K., Rose, M. (1991). *RFC 1213 – Management Information Base for Network Management of TCP/IP-based internets: MIB-II*. IETF. https://www.rfc-editor.org/rfc/rfc1213
- Net-SNMP. *Documentation et manuels (snmpd.conf, net-snmp-create-v3-user)*. http://www.net-snmp.org/docs/
- LibreNMS. *Install LibreNMS*. https://docs.librenms.org/Installation/Install-LibreNMS/ (consulté le 7 décembre 2026)
 
## Utilisation de l'IA
 
L'assistant Claude (Anthropic) a été utilisé comme guide pendant l'installation de l'infrastructure (commandes, diagnostic des problèmes), pour proposer une première structure et un brouillon de cette synthèse, et pour relire le texte final. Le brouillon a ensuite été entièrement retravaillé et reformulé par l'auteur, et toutes les observations (captures, commandes, résultats) proviennent de notre propre infrastructure.
 