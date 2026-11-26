# 🖥️ Application Station

> **Station de travail / suite interactive de démonstration LyuX (PyQt6).**

`station` permet de tester rapidement des scénarios lycée **sans attendre une installation VM complète**.

---

## ✨ Scénarios simulés

| Scénario | Ce qu'on peut tester |
|---|---|
| 🔐 **Écran de connexion** | Profils Éléves 1G1 (B204), 1G2 (S102), Enseignants, Vie Scolaire, Direction |
| 🖥️ **Bureau KDE Plasma** | Barre des tâches, menu, indicateurs, espace personnel simulé, partages classes |
| 👨‍🏫 **Console enseignant (Veyon)** | Vue mosaïque, verrouillage écrans, reset mot de passe élève |
| 🆘 **Widget Helpdesk** | Création ticket avec capture via [Application Report](Application-Report) |
| ⚡ **Enrôlement express** | Attribution salle, hostname auto, profil matière |

---

## 🚀 Lancement local

```bash
cd lyux-desktop/applications/station
pip install -r requirements.txt
python src/main.py
```

---

## ⚠️ Notes

- Outil de **simulation/démo/test rapide** — ne remplace pas la validation sur VM/poste réel.
- Les identifiants de démo doivent rester confinés au **lab/test**.

---

## 🔗 Source

- [`applications/station/`](https://github.com/Luux-Manchot/lyux-desktop/tree/dev/applications/station)
