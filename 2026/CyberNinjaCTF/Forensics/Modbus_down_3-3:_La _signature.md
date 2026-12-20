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

### Démarche :
- On a trouver precedement (dans le modbus down 1/3) que l'ip de l'attaquant est 10.20.1.66
- On a trier dans le modbus_down 2/2 par protocole modbus dans la barre de recherche wireshark avec "modbus" (afin de trouver la bonne requete)

On trie donc par protocole modbus et par l'ip de l'attaquant pour obtenir toute les requetes modbus emise par l'attaquant avec : 

    modbus && ip.addr = 10.20.1.66

On constate des bouts de flag dans les dernieres requètes (chronologiquement)

![1](image/1.png)
![2](image/2.png)
![3](image/3.png)

FLAG : 

    CNC{m0dbu5_h45_n0_4uth3nt1c4t10n}
