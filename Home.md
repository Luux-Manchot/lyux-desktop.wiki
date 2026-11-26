# 🖥️ Wiki LyuX Desktop

Bienvenue sur le wiki de **`lyux-desktop`** — le poste client LyuX (**Debian 13 / KDE Plasma 6**).

> 💡 Ce wiki documente tout ce qui concerne le **poste client** : applications, expérience utilisateur, enrôlement poste, compatibilité logicielle.  
> Les sujets **build/ISO/Ansible** vivent dans les docs du repo [`lyux-os-builder/docs`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs) (pas de wiki dédié), les sujets **serveur/API/infra** sur [`lyux-server`](https://github.com/Luux-Manchot/lyux-server/wiki).  
> L'ancien wiki `Luux-Manchot/LyuX` reste archivé comme index historique.

---

## 🗂️ Carte des sources (repo -> wiki)

| Page wiki | Source principale dans le repo |
|---|---|
| Home | [`README.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/README.md) |
| Applications | [`applications/README.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/applications/README.md) |
| Application Welcome | [`applications/welcome/README.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/applications/welcome/README.md) |
| Application Station | [`applications/station/README.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/applications/station/README.md) |
| Application Report | [`applications/report/README.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/applications/report/README.md) |
| Application Enrollment | [`applications/enrollment/README.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/applications/enrollment/README.md) |
| Créer un poste client | ✅ *migré ici* (l'ancien `docs/COMMENT_CREER_UN_POSTE.md` a été supprimé du repo) |
| Logiciels et compatibilité | ✅ *migré ici* (l'ancien `docs/logiciels-compatibilite.md` a été supprimé du repo) |
| Guide utilisateur poste | ✅ *migré ici* — `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` a été **scindé** (poste ici, serveur sur `lyux-server`, lab non migré) puis supprimé |
| Dépannage console & maintenance | `os-builder/docs/GUIDE_CLES_MAINTENANCE_ADMIN.md` *(version à jour & corrigée)* + `applications/enrollment/src/maintenance.py` |
| Déploiement en salle pilote | ✅ *migré ici* depuis `os-builder/docs/guide-deploiement-salle.md` |
| Déploiement image master & OOBE | ✅ *migré ici* depuis `os-builder/docs/deploiement-image-master-oobe.md` (identifiants retirés, unité corrigée) |

---

## 🔀 Docs à déplacer vers d'autres wikis

| Document | Cible recommandée | Pourquoi |
|---|---|---|
| `lyux-desktop/docs/METHODE_BUILD_CLIENT.md` | 🏗️ [`os-builder/docs/`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs) | Build ISO, Ansible, capture master, overlay → **version unique dans os-builder** |
| `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` (sections serveur) | 🧰 [`lyux-server` wiki](https://github.com/Luux-Manchot/lyux-server/wiki) | Cockpit, LAM, GLPI admin, Traefik, Kuma, Docker |
| .github/docs/GUIDE_UTILISATEUR_COMPLET.md (sections build/déploiement) | 🏗️ [`os-builder/docs/`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs) | Build ISO, Ansible, déploiement (pas de wiki dédié) |
| `PROJECT.md`, `ROADMAP.md`, `TEST_INFRA.md` | 🗃️ Wiki central / org | Vision transverse multi-repos |

---

## 🔗 Écosystème LyuX

| Repo | Rôle | Wiki |
|---|---|---|
| `lyux-desktop` | Poste client, apps, UX KDE | **Vous êtes ici** |
| `lyux-server` | API, Cockpit, infra, annuaire, services | [Wiki](https://github.com/Luux-Manchot/lyux-server/wiki) |
| `lyux-os-builder` | ISO, Ansible, profil desktop, déploiement | 📁 [`docs/`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs) *(pas de wiki — doc à côté du code)* |
| `LyuX` *(archivé)* | Ancien monorepo / index historique | [Wiki](https://github.com/Luux-Manchot/LyuX/wiki) |
