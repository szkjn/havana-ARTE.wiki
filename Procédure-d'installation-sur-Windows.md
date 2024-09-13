L'utilisation du logiciel nécessite deux étapes préliminaires:

1. L'installation de Python
2. La configuration de votre accès à l'API OpenAI

Ce document vous guide pour l'installation sur **Windows**. Pour une installation sur **MacOS**, se référer à la [Procédure d'installation sur MacOS](https://github.com/szkjn/havana-ARTE/wiki/Proc%C3%A9dure-d'installation-sur-MacOS)

Si vous avez déjà effectuer ces deux étapes, vous pouvez procéder au [Manuel d'utilisation sur Windows](https://github.com/szkjn/havana-ARTE/wiki/Manuel-d'utilisation-sur-Windows).

## Installation Python

1. Télécharger Python version 3.10.9 (disponible [ici](https://www.python.org/ftp/python/3.10.9/python-3.10.9-amd64.exe)).
2. Ouvrir le fichier `python-3.10.9-amd64.exe` téléchargé et procéder à l'installation.
3. **ATTENTION:** Cocher la case **Add Python to PATH** ou **Ajoutez Python au chemin d'accès (PATH)** afin d'ajouter automatiquement l'exécutable Python à la variable PATH de votre OS.

## Configuration de votre accès à l'API OpenAI.

Le logiciel nécessite une connexion à l'API OpenAI pour fonctionner. La connexion doit se faire de manière sécurisée via une clef API propre à chaque utilisateur·ice. Cette clef API vous sera attribuée par l'administrateur OpenAI du Groupe Havana.

1.  Récupérer la clef API qui vous a été assignée par l'administrateur OpenAI.
2.  Copier-coller la clef API sur un bloc-notes.
3.  Tapez "variable" dans la barre de recherche de votre poste Windows.
4.  Cliquez **Ouvrir** (**Open**) en sélectionnant **Modifier les variables d'environnement système** (**Edit the system environment variables**).

    ![image](https://github.com/user-attachments/assets/87a316ef-f889-4050-835b-c30a566229dc)

5.  Dans la fenêtre **Propriétés Système** (**System Properties**), cliquer sur **Variables d'environnement** (**Environment Variables**).

    ![image](https://github.com/user-attachments/assets/3918a551-d3fe-4e91-a60c-5e3d127cdda3)

6.  Dans les variables utilisateur (user variables), cliquez sur **Nouvelle** (**New**).

    ![image](https://github.com/user-attachments/assets/6a698dbd-4e7f-4b59-88a9-1ce2c538b72f)

7.  Ajouter une nouvelle variable utilisateur en spécifiant:

    - **Nom de la variable** (**Variable name**): `OPENAI_API_KEY_HAVANA`
    - **Valeur de la variable** (**Variable value**): Insérer ici la clef API collée dans le bloc-notes

    ![image](https://github.com/user-attachments/assets/aa699235-5db8-4f84-861e-cedb89f56c80)

8.  Sauvegarder la nouvelle clef en cliquant sur `OK`.
9.  Puis `OK` à nouveau pour fermer la fenêtre des **Variables d'environnement** (**Environment Variables**).
10. Puis `OK` à nouveau pour fermer la fenêtre des **Propriétés Système** (**System Properties**).

## Étape suivante

Maintenant que vous avez installé Python et configuré votre clef API dans vos variables d'environnement, vous pouvez procéder au [Manuel d'utilisation sur Windows](https://github.com/szkjn/havana-ARTE/wiki/Manuel-d'utilisation-sur-Windows).
