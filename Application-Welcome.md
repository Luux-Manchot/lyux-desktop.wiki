# Application Welcome

> **Assistant de premier démarrage et guide utilisateur interactif (PyQt6).**

`lyux-welcome` s'ouvre à la première ouverture de session d'un utilisateur sur un poste LyuX.

## Fonctionnalités

1. **Détection automatique du profil** : Élève, Enseignant, Vie Scolaire ou Technicien.
2. **Parcours guidé personnalisé** :
   - **Bienvenue & Identité** : présentation du compte et de l'environnement.
   - **Gestion des fichiers** : `~/Espace_Personnel` et partages de classe qui suivent l'utilisateur.
   - **Sécurité & mot de passe** : rappel des règles et bouton de définition du mot de passe.
   - **Outils pédagogiques** : présentation selon le rôle (Veyon pour profs, Thonny/LibreOffice pour élèves, etc.).
   - **Assistance & support** : raccourci vers `lyux-report`.
3. **Mémorisation** : dépose `~/.config/lyux/.welcomed` pour ne pas réapparaître à chaque session. Reste accessible depuis le menu (*"Guide de Bienvenue LyuX"*).

## Lancement local

```bash
cd lyux-desktop/applications/welcome
pip install -r requirements.txt
python src/main.py
```

## Structure

```text
welcome/
├── requirements.txt
├── lyux-welcome.desktop
├── src/
│   ├── main.py
│   └── role_detector.py
└── README.md
```

## Source

- Repo : [`lyux-desktop/applications/welcome`](https://github.com/Luux-Manchot/lyux-desktop/tree/dev/applications/welcome)
