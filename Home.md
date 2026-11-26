# Wiki LyuX Desktop

Bienvenue sur le wiki du dépôt **`lyux-desktop`** (poste client LyuX, Debian 13 / KDE Plasma 6).

> Ce wiki reprend et structure la documentation orientée **poste client**. La documentation de build/ISO/Ansible est principalement portée par le wiki de [`lyux-os-builder`](https://github.com/Luux-Manchot/lyux-os-builder/wiki). La documentation serveur/API/infra est portée par [`lyux-server`](https://github.com/Luux-Manchot/lyux-server/wiki). L'ancien wiki central `Luux-Manchot/LyuX` reste archivé comme index historique.

## Pages

- [Guide utilisateur poste](Guide-utilisateur-poste) — connexion, bureau, partages, Veyon, signalement, FAQ.
- [Applications](Applications) — vue d'ensemble des apps du poste.
  - [Welcome](Application-Welcome)
  - [Station](Application-Station)
  - [Report](Application-Report)
  - [Enrollment](Application-Enrollment) *(chemin historique)*
- [Créer un poste client](Creer-un-poste-client) — procédure opérateur du boot ISO à la vérification.
- [Logiciels et compatibilité](Logiciels-et-compatibilite) — matrice logiciels Windows/Linux/alternatives.

## Sources dans le dépôt

| Page wiki | Source principale (repo) |
|---|---|
| Home | `lyux-desktop/README.md` |
| Applications | `lyux-desktop/applications/README.md` + READMEs des apps |
| Créer un poste client | `lyux-desktop/docs/COMMENT_CREER_UN_POSTE.md` |
| Logiciels et compatibilité | `lyux-desktop/docs/logiciels-compatibilite.md` |
| Guide utilisateur poste | extrait/adaptation de `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` (parties poste/client) |

## À déplacer vers d'autres wikis

| Document | Destination recommandée | Raison |
|---|---|---|
| `lyux-desktop/docs/METHODE_BUILD_CLIENT.md` | Wiki `lyux-os-builder` | Build ISO, Ansible, capture master, overlay : domaine os-builder. |
| `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` (sections services web, Cockpit, LAM, GLPI admin, Traefik, Kuma, déploiement serveur) | Wiki `lyux-server` / doc transverse | Administration serveur/infra. |
| `.github/docs/PROJECT.md`, `ROADMAP.md`, `TEST_INFRA.md` | Wiki central archivé ou wiki transverse/org | Vision/projet transverse multi-repos. |
