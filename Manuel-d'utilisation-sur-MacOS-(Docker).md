Assurez-vous d'avoir effectuer les étapes de configuration spécifiées dans la [Procédure d'installation sur MacOS (Docker)](<https://github.com/szkjn/havana-ARTE/wiki/Proc%C3%A9dure-d'installation-sur-MacOS-(Docker)>) avant de passer à la suite.

Pour une utilisation **sans Docker**, se référer au [Manuel d'utilisation sur MacOS](https://github.com/szkjn/havana-ARTE/wiki/Manuel-d'utilisation-sur-MacOS).

Pour une utilisation sur **Windows**, se référer au [Manuel d'utilisation sur Windows](https://github.com/szkjn/havana-ARTE/wiki/Manuel-d'utilisation-sur-Windows).

## Première utilisation

1. Assurez-vous que l'application **Docker Desktop** est lancée.
2. Récupérer les fichiers `arte_image.tar` et `run_ARTE_MacOS_Docker.command` qui vous ont été fournis.
3. Placer les deux fichiers dans un dossier nommé `ARTE` sur votre Bureau.
4. Ouvrir le Terminal et naviguer vers le dossier en question :
   ```sh
   cd ~/Desktop/ARTE
   ```
5. Autoriser l'exécution du script :
   ```sh
   chmod +x run_ARTE_MacOS_Docker.command
   ```
6. Exécuter le script :

   ```sh
   ./run_ARTE_MacOS_Docker.command
   ```

   L'exécution du script déclenche les étapes suivantes :

   1. Chargement de l'image Docker (`arte_image.tar`)
   2. Création des dossiers `input` et `output`
   3. Création de l'environnement Python et installation des dépendances

7. Une fois les dépendances installées, l'interface graphique (GUI) du logiciel s'ouvre automatiquement: **le logiciel est prêt à l'usage**.
8. Pour traiter un fichier, cliquer sur **Rechercher** ou glisser-déposer un fichier dans l'interface.
9. Une fois que le fichier a été sélectionné/déposé, le traitement débute automatiquement. Le temps de traitement varie entre 30 et 60 secondes. **Pendant ce temps, il est impossible d'interagir avec l'interface graphique**.
10. Une fois le document traité, deux fenêtres s'ouvrent automatiquement:

- Le document PDF initial
- Le document DOCX généré

## Utilisation

à venir

## Nota Bene

Il est nécessaire de passer en revue le résultat afin de **s'assurer de la correspondance des informations** entre le document généré et le document initial.

Le logiciel n'a pas pour but de générer la version finale du document. Il a pour but de vous assister et de vous **accélerer les phases d'extraction d'informations pertinentes et de formatage**.

Il est donc important de considérer le résultat comme un brouillon formaté qui nécessitera des **ajustements, corrections et/ou améliorations de votre part**.

### Points d'attention particuliers:

- Vérifier l'exactitude du nombre d'années d'expérience.
- Vérifier la pertinence du résumé généré.
- Vérifier la bonne attribution du genre du candidat ou de la candidate.
- Vérifier l'exhaustivité des expériences professionnelles.
