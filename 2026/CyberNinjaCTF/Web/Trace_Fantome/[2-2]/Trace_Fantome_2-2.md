# Write-Up Trace Fantome [2/2]

- **Nom** : Trace Fantome [2/2]
- **Catégories** : Web
- **Points** : 706
- **Difficulté** : Moyen

Nous sommes donc arrivés sur le dashboard admin et on souhaite recuperer le fichier NOCTURNE-07 qui est scellé donc inaccessible en apparence.
On peut alors recheck le code source de la page et on peut voir que chaque telechargement mene a un lien : 

![source code](1.png)

Donc on peut essayer de reconstituer avec le lien qu'on a obtenu ` /admin/evidence?case=INC-2026-016 ` et le nom du fichier ` NOCTURNE-07 ` : 

    http://dyn-01.cnc.oteria.fr:12886/admin/evidence?case=NOCTURNE-07

ça a marcher, le fichier NOCTURNE-07 a bien été téléchargé (disponible en annexe) 

FLAG : 

    CNC{f37719d1a26e170fcc38472f1a6120d9}
