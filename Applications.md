# 📦 Applications du poste LyuX

Les applications poste sont dans [`lyux-desktop/applications/`](https://github.com/Luux-Manchot/lyux-desktop/tree/dev/applications).

> ℹ️ Les dossiers sont nommés sans préfixe `lyux-` : `welcome/`, `station/`, `report/`, `enrollment/`.  
> Les noms `.desktop` et units systemd gardent le préfixe historique pour compatibilité déploiement.

---

## 🧩 Vue d'ensemble

| App | Rôle | Statut | Page |
|---|---|---:|---|
| 👋 **welcome** | Assistant premier démarrage, guide par rôle | Déployée / autostart | [Application Welcome](Application-Welcome) |
| 🖥️ **station** | Station de démo/simulation, scénarios lycée, Veyon | Test / simulation | [Application Station](Application-Station) |
| 🆘 **report** | Signalement incident + métadonnées + capture | Intégration GLPI/API | [Application Report](Application-Report) |
| ⚡ **enrollment** | Enrôlement OTP / preseed-Calamares | Chemin historique | [Application Enrollment](Application-Enrollment) |

> 🗑️ `lyux-cli` a été supprimé (inutilisé).

---

## 🚀 Démarrage rapide (dev)

```bash
# Depuis lyux-desktop/applications
python station/src/main.py

# Vérifier les métadonnées machine
python report/src/system_info.py
```

---

## 📦 Déploiement cible

Les applications sont installées dans `/opt/lyux/apps/<nom>/` par la chaîne de build.

- Procédure poste : [Créer un poste client](Creer-un-poste-client)
- Build/Ansible/ISO : [wiki lyux-os-builder](https://github.com/Luux-Manchot/lyux-os-builder/wiki)

---

## 🔗 Source

- [`applications/README.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/applications/README.md)
