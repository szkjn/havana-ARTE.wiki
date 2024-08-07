Assurez-vous d'avoir effectuer les étapes de configuration spécifiées dans la [Procédure d'installation sur MacOS](https://github.com/szkjn/havana-ARTE/wiki/Proc%C3%A9dure-d'installation-sur-MacOS) avant de passer à la suite.

Pour une utilisation sur **Windows**, se référer au [Manuel d'utilisation sur Windows](https://github.com/szkjn/havana-ARTE/wiki/Manuel-d'utilisation-sur-Windows).

## Première utilisation

1. Récupérer le fichier compressé `ARTE.zip` qui vous a été fourni.
2. Déplacer le fichier sur votre Bureau.
3. Extraire le contenu du fichier sur votre Bureau.
4. Ouvrir le dossier `ARTE` que vous venez de décompresser et extraire. **Attention**, si le dossier ne s'appelle pas `ARTE`, le renommer ainsi.
5. Paramétrer les autorisations du fichier exécutable:
   1. Ouvrir le Terminal sur votre Mac.
   2. Configurer l'exécution du fichier avec les commandes suivantes :
      ```sh
      tr -d '\r' < ~/Desktop/ARTE/run_ARTE_MacOS.command > ~/Desktop/ARTE/run_ARTE_MacOS_fixed.command
      mv ~/Desktop/ARTE/run_ARTE_MacOS_fixed.command ~/Desktop/ARTE/run_ARTE_MacOS.command
      chmod +x ~/Desktop/ARTE/run_ARTE_MacOS.command
      ```
   3. Vous pouvez fermer le Terminal.
6. Cliquer-droit sur le fichier `run_ARTE_MacOS.command`, puis sélectionner **Créer un alias**.
7. Déplacer le fichier `run_ARTE_MacOS.command alias` que vous venez de créer sur votre Bureau, puis le renommer `Ouvrir havana ARTE`.
8. Fermer les fenêtres ouvertes jusqu'ici. Dorénavant, vous n'aurez plus qu'à double-cliquer sur ce raccourci `Ouvrir havana ARTE` pour lancer le logiciel.

9. Ouvrir le logiciel en double-cliquant sur `Ouvrir havana ARTE`.
10. Lors de la première utilisation, le logiciel installe les dépendances nécessaires à son bon fonctionnement. Cela peut prendre quelques minutes.
11. Une fois les dépendances installées, l'interface graphique (GUI) du logiciel s'ouvre automatiquement: **le logiciel est prêt à l'usage**.
12. Pour traiter un fichier, cliquer sur **Rechercher** ou glisser-déposer un fichier dans l'interface.
13. Une fois que le fichier a été sélectionné/déposé, le traitement débute automatiquement. Le temps de traitement varie entre 30 et 60 secondes. **Pendant ce temps, il est impossible d'interagir avec l'interface graphique**.
14. Une fois le document traité, deux fenêtres s'ouvrent automatiquement:

- Le document PDF initial
- Le document DOCX généré

## Utilisation

1. Ouvrir le logiciel en double-cliquant sur `Ouvrir havana ARTE`.
2. Une fois l'interface graphique (GUI) ouverte, vous pouvez interagir avec le logiciel.
3. Pour traiter un fichier, cliquer sur `Rechercher` ou glisser-déposer un fichier dans l'interface.
4. Une fois que le fichier a été sélectionné/déposé, le traitement débute automatiquement. Le temps de traitement varie entre 30 et 60 secondes. Pendant ce temps, il est impossible d'interagir avec l'interface graphique.
5. Une fois le document traité, deux fenêtres s'ouvrent automatiquement:
   - Le document PDF initial
   - Le document DOCX généré

## Nota Bene

Il est nécessaire de passer en revue le résultat afin de **s'assurer de la correspondance des informations** entre le document généré et le document initial.

Le logiciel n'a pas pour but de générer la version finale du document. Il a pour but de vous assister et de vous **accélerer les phases d'extraction d'informations pertinentes et de formatage**.

Il est donc important de considérer le résultat comme un brouillon formaté qui nécessitera des **ajustements, corrections et/ou améliorations de votre part**.

### Points d'attention particuliers:

- Vérifier l'exactitude du nombre d'années d'expérience.
- Vérifier la pertinence du résumé généré.
- Vérifier la bonne attribution du genre du candidat ou de la candidate.
- Vérifier l'exhaustivité des expériences professionnelles.
