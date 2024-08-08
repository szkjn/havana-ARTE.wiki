L'utilisation du logiciel via une image **Docker** nécessite deux étapes préliminaires :

1. L'installation de **Docker Desktop**
2. La configuration de votre accès à l'API OpenAI

Ce document vous guide pour l'installation sur **MacOS (Docker)**. Pour une installation sur **Windows**, se référer à la [Procédure d'installation sur Windows](https://github.com/szkjn/havana-ARTE/wiki/Proc%C3%A9dure-d'installation-sur-Windows)

Si vous avez déjà effectué ces deux étapes, vous pouvez procéder au [Manuel d'utilisation sur MacOS](https://github.com/szkjn/havana-ARTE/wiki/Manuel-d'utilisation-sur-MacOS).

## Installation Docker Desktop

### ATTENTION, **Docker** ne supporte que les versions macOS les plus récentes

![image](https://github.com/user-attachments/assets/2328d57b-223e-4851-97a7-76fa6d8aa2e8)

1. Télécharger la version de **Docker Desktop** correspondant à votre processeur MacOS [ici](https://docs.docker.com/desktop/install/mac-install/), et suivre les étapes indiquées dans la documentation officielle pour procéder à l'installation.

## Configuration de votre accès à l'API OpenAI.

Le logiciel nécessite une connexion à l'API OpenAI pour fonctionner. La connexion doit se faire de manière sécurisée via une clef API propre à chaque utilisateur·ice. Cette clef API vous sera attribuée par l'administrateur OpenAI du Groupe Havana.

1. Récupérer la clef API qui vous a été assignée par l'administrateur OpenAI.
2. Copier-coller la clef API sur un fichier texte vierge.
3. Ouvrir Terminal sur votre Mac.
4. Ouvrir le fichier de profil de votre shell (généralement `.bash_profile`, `.zshrc` ou `.profile` selon le shell que vous utilisez). Pour `zsh`, utilisez `nano ~/.zshrc`.

   ```sh
   nano ~/.zshrc
   ```

5. Ajouter la ligne suivante au fichier pour définir la variable d'environnement :

   ```sh
   export OPENAI_API_KEY_HAVANA="<InsérerClefAPI>"
   ```

   **ATTENTION**:

   - Ne pas rajouter d'espace (whitespace).
   - Ne pas oublier les guillemets doubles avant et après votre clef API.

6. Sauvegarder le fichier et quitter l'éditeur en appuyant sur **Ctrl+X** puis **Y** puis **Entrée**.

7. Charger les nouvelles configurations en tapant la commande suivante :

   ```sh
   source ~/.zshrc
   ```

8. Vérifier que la variable d'environnement est correctement définie en tapant :

   ```sh
   echo $OPENAI_API_KEY_HAVANA
   ```

## Étape suivante

Maintenant que vous avez installé Python et configuré votre clef API dans vos variables d'environnement, vous pouvez procéder au [Manuel d'utilisation sur MacOS (Docker)](<https://github.com/szkjn/havana-ARTE/wiki/Manuel-d'utilisation-sur-MacOS-(Docker)>).
