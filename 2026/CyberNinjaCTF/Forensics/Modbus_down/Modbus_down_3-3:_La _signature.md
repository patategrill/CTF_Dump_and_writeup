# Write-up Modbus Down [3/3] : La signature

- **Nom** : Modbus Down [3/3] : La signature
- **Catégorie** : Forensic
- **Points** :
- **Difficulté** : Facile

### Description : 
12 décembre, 03h14. Les 12 départs HTA du poste nord viennent de s'ouvrir d'un coup : un quartier entier du 18e est dans le noir. L'équipe OT a récupéré une capture réseau du segment automates (VLAN 20). Lights-Out est passé par là. Retrouvez ce qu'il a fait.

Après son forfait, Lights-Out a laissé un message dans la mémoire de l'automate. Retrouvez-le.

Format : CNC{...}

(la capture est disponible dans le dossier Modbus_down sous le nom de modbus_down.pcap)

on peut alors trier par protocole modbus comme et par l'ip 10.20.1.66 (ip de l'attaquant trouver dans le 1/3)
