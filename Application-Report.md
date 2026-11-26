# Application Report

> **Widget de signalement d'incidents avec métadonnées système et intégration GLPI/API (PyQt6).**

`lyux-report` permet à un élève ou enseignant de déclarer un problème depuis le bureau.

## Fonctionnalités

1. **Pré-remplissage technique** : hostname, salle/emplacement, utilisateur, IP locale, date/heure, version OS, charge CPU/mémoire.
2. **Formulaire simplifié** : catégorie (Écran/Affichage, Logiciel/Application, Clavier/Souris, Impression, Compte/Mot de passe, Autre), description, option capture d'écran.
3. **Transmission** : envoi vers l'API REST GLPI ou l'API centrale LyuX Control ; affichage du numéro de ticket.

## Lancement local

```bash
cd lyux-desktop/applications/report
pip install -r requirements.txt
python src/main.py
```

## Structure

```text
report/
├── requirements.txt
├── lyux-report.desktop
├── src/
│   ├── main.py
│   ├── system_info.py
│   └── glpi_client.py
└── README.md
```

## Côté serveur

La réception/gestion des tickets se fait côté serveur (GLPI/API). Voir le wiki [`lyux-server`](https://github.com/Luux-Manchot/lyux-server/wiki) pour la configuration GLPI/API.

## Source

- Repo : [`lyux-desktop/applications/report`](https://github.com/Luux-Manchot/lyux-desktop/tree/dev/applications/report)
