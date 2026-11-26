# 🖥️ Wiki LyuX Desktop

Bienvenue sur le wiki de **`lyux-desktop`** — le poste client LyuX (**Debian 13 / KDE Plasma 6**).

> 💡 Ce wiki documente tout ce qui concerne le **poste client** : applications, expérience utilisateur, enrôlement poste, compatibilité logicielle.  
> Les sujets **build/ISO/Ansible** vont sur [`lyux-os-builder`](https://github.com/Luux-Manchot/lyux-os-builder/wiki), les sujets **serveur/API/infra** sur [`lyux-server`](https://github.com/Luux-Manchot/lyux-server/wiki).  
> L'ancien wiki `Luux-Manchot/LyuX` reste archivé comme index historique.

---

## 🧭 Navigation rapide

| Page | Description |
|---|---|
| 🚀 [Guide utilisateur poste](Guide-utilisateur-poste) | Connexion, bureau, partages, Veyon, signalement, FAQ |
| 📦 [Applications](Applications) | Vue d'ensemble des apps du poste |
| 👋 [Application Welcome](Application-Welcome) | Assistant de premier démarrage |
| 🖥️ [Application Station](Application-Station) | Station/démo/simulation lycée |
| 🆘 [Application Report](Application-Report) | Signalement d'incident GLPI/API |
| ⚡ [Application Enrollment](Application-Enrollment) | Enrôlement OTP *(chemin historique)* |
| 🛠️ [Créer un poste client](Creer-un-poste-client) | Du boot ISO à la vérification du poste |
| 📊 [Logiciels et compatibilité](Logiciels-et-compatibilite) | Matrice logiciels & alternatives |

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
| Créer un poste client | [`docs/COMMENT_CREER_UN_POSTE.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/docs/COMMENT_CREER_UN_POSTE.md) |
| Logiciels et compatibilité | [`docs/logiciels-compatibilite.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/docs/logiciels-compatibilite.md) |
| Guide utilisateur poste | Extrait adapté de `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` |

---

## 🔀 Docs à déplacer vers d'autres wikis

| Document | Cible recommandée | Pourquoi |
|---|---|---|
| `lyux-desktop/docs/METHODE_BUILD_CLIENT.md` | 🏗️ [`lyux-os-builder` wiki](https://github.com/Luux-Manchot/lyux-os-builder/wiki) | Build ISO, Ansible, capture master, overlay |
| `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` (sections serveur) | 🧰 [`lyux-server` wiki](https://github.com/Luux-Manchot/lyux-server/wiki) | Cockpit, LAM, GLPI admin, Traefik, Kuma, Docker |
| .github/docs/GUIDE_UTILISATEUR_COMPLET.md (sections build/déploiement) | 🏗️ [lyux-os-builder wiki](https://github.com/Luux-Manchot/lyux-os-builder/wiki) | Build ISO, Ansible, déploiement |
| `PROJECT.md`, `ROADMAP.md`, `TEST_INFRA.md` | 🗃️ Wiki central / org | Vision transverse multi-repos |

---

## 🔗 Écosystème LyuX

| Repo | Rôle | Wiki |
|---|---|---|
| `lyux-desktop` | Poste client, apps, UX KDE | **Vous êtes ici** |
| `lyux-server` | API, Cockpit, infra, annuaire, services | [Wiki](https://github.com/Luux-Manchot/lyux-server/wiki) |
| `lyux-os-builder` | ISO, Ansible, profil desktop, déploiement | [Wiki](https://github.com/Luux-Manchot/lyux-os-builder/wiki) |
| `LyuX` *(archivé)* | Ancien monorepo / index historique | [Wiki](https://github.com/Luux-Manchot/LyuX/wiki) |
