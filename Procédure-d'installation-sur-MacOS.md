L'utilisation du logiciel nécessite deux étapes préliminaires :

1. L'installation de Python
2. La configuration de votre accès à l'API OpenAI

Ce document vous guide pour l'installation sur **MacOS**. Pour une installation sur **Windows**, se référer à la [Procédure d'installation sur Windows](https://github.com/szkjn/havana-ARTE/wiki/Proc%C3%A9dure-d'installation-sur-Windows)

Si vous avez déjà effectué ces deux étapes, vous pouvez procéder au [Manuel d'utilisation sur MacOS](https://github.com/szkjn/havana-ARTE/wiki/Manuel-d'utilisation-sur-MacOS).

## Installation Python

1. Télécharger Python version 3.10.9 (disponible [ici](https://www.python.org/ftp/python/3.10.9/python-3.10.9-macos11.pkg)).
2. Ouvrir le fichier `python-3.10.9-macos11.pkg` téléchargé et procéder à l'installation.
3. Vous pouvez fermer la fenêtre `Python 3.10` qui s'ouvre automatiquement.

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

Maintenant que vous avez installé Python et configuré votre clef API dans vos variables d'environnement, vous pouvez procéder au [Manuel d'utilisation sur MacOS](https://github.com/szkjn/havana-ARTE/wiki/Manuel-d'utilisation-sur-MacOS).
