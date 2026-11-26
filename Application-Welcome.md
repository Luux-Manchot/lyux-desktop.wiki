# 👋 Application Welcome

> **Assistant de premier démarrage et guide utilisateur interactif (PyQt6).**

`lyux-welcome` s'ouvre automatiquement à la **première ouverture de session** d'un utilisateur sur un poste LyuX.

---

## ✨ Fonctionnalités

| Fonction | Détail |
|---|---|
| 🔍 **Détection du profil** | Élève, Enseignant, Vie Scolaire ou Technicien |
| 🧭 **Parcours guidé** | Bienvenue, identité, fichiers, sécurité, outils, assistance |
| 📁 **Gestion des fichiers** | Explication de `~/Espace_Personnel` et des partages de classe |
| 🔐 **Sécurité** | Rappel des règles + bouton de définition du mot de passe |
| 🧰 **Outils pédagogiques** | Présentation adaptée au rôle (Veyon, Thonny, LibreOffice...) |
| 🆘 **Assistance** | Raccourci vers [Application Report](Application-Report) |
| 💾 **Mémorisation** | Marqueur `~/.config/lyux/.welcomed` ; relançable depuis le menu |

---

## 🚀 Lancement local

```bash
cd lyux-desktop/applications/welcome
pip install -r requirements.txt
python src/main.py
```

---

## 📂 Structure

```text
welcome/
├── requirements.txt
├── lyux-welcome.desktop
├── src/
│   ├── main.py
│   └── role_detector.py
└── README.md
```

---

## 🔗 Source

- [`applications/welcome/`](https://github.com/Luux-Manchot/lyux-desktop/tree/dev/applications/welcome)
