# 🆘 Application Report

> **Widget de signalement d'incidents avec métadonnées système et intégration GLPI/API (PyQt6).**

`lyux-report` permet à un élève ou enseignant de déclarer un problème en quelques secondes depuis le bureau.

---

## ✨ Fonctionnalités

| Fonction | Détail |
|---|---|
| 🧾 **Pré-remplissage** | Hostname, salle, utilisateur, IP, date/heure, OS, CPU/mémoire |
| 📝 **Formulaire simple** | Catégorie, description, option capture d'écran |
| 🎫 **Transmission** | Envoi vers GLPI ou API LyuX Control, retour du numéro de ticket |

### Catégories typiques

- Écran / Affichage
- Logiciel / Application
- Clavier / Souris
- Impression
- Compte / Mot de passe
- Autre

---

## 🚀 Lancement local

```bash
cd lyux-desktop/applications/report
pip install -r requirements.txt
python src/main.py
```

---

## 📂 Structure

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

---

## 🧰 Côté serveur

La réception et la gestion des tickets se font côté serveur (GLPI/API).  
👉 Voir [wiki lyux-server](https://github.com/Luux-Manchot/lyux-server/wiki).

---

## 🔗 Source

- [`applications/report/`](https://github.com/Luux-Manchot/lyux-desktop/tree/dev/applications/report)
