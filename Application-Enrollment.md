# ⚡ Application Enrollment

> **Assistant d'enrôlement / initialisation machine (chemin historique preseed/Calamares).**

`enrollment` était utilisé pour le premier démarrage d'un poste vierge dans l'ancien flux.

---

## 📌 Statut

| Élément | Statut |
|---|---|
| Flux preseed / Calamares | 🕰️ Historique |
| Nouvel installateur autonome `lyux-installer.sh` | ✅ Flux recommandé (`POST /api/v1/parc/enroll`) |

👉 Voir [Créer un poste client](Creer-un-poste-client) pour le flux actuel.

---

## 🔄 Flux historique

```mermaid
sequenceDiagram
    participant USB as 💻 Poste vierge (USB LyuX)
    participant API as 🌐 LyuX Control API
    participant GIT as ⚙️ Dépôt Ansible local

    USB->>API: 1. Détection serveur & test connexion
    USB->>API: 2. Envoi informations machine
    API-->>USB: 3. Hostname + profil de salle
    USB->>USB: 4. Application hostname local
    USB->>GIT: 5. ansible-pull (profil salle)
    GIT-->>USB: 6. Installation logiciels & jonction domaine
    USB->>USB: 7. Redémarrage prêt à l'emploi
```

---

## 📂 Structure

```text
enrollment/
├── requirements.txt
├── systemd/lyux-enrollment.service
├── src/
│   ├── enroll.py
│   └── hardware.py
└── README.md
```

---

## 🔗 Source

- [`applications/enrollment/`](https://github.com/Luux-Manchot/lyux-desktop/tree/dev/applications/enrollment)
