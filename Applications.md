# Applications du poste LyuX

Les applications poste sont regroupées dans [`lyux-desktop/applications/`](https://github.com/Luux-Manchot/lyux-desktop/tree/dev/applications).

> Les dossiers sont nommés sans préfixe `lyux-` : `welcome/`, `station/`, `report/`, `enrollment/`. Les noms `.desktop` et units systemd conservent le préfixe historique pour compatibilité déploiement.

## Vue d'ensemble

| App | Rôle | Statut | Page |
|---|---|---|---|
| **welcome** | Assistant de premier démarrage, guide par rôle | Déployée / autostart | [Application Welcome](Application-Welcome) |
| **station** | Station/simulation graphique, supervision Veyon, scénarios lycée | Application de test/simulation | [Application Station](Application-Station) |
| **report** | Signalement d'incident avec métadonnées système + capture | Intégration GLPI/API | [Application Report](Application-Report) |
| **enrollment** | Enrôlement OTP / preseed-Calamares (historique) | Chemin historique | [Application Enrollment](Application-Enrollment) |

`lyux-cli` a été supprimé (inutilisé).

## Démarrage rapide (dev)

```bash
# Depuis lyux-desktop/applications
python station/src/main.py
python report/src/system_info.py
```

## Déploiement cible

Les applications sont installées dans `/opt/lyux/apps/<nom>/` par la chaîne de build. Voir [Créer un poste client](Creer-un-poste-client) et le wiki [`lyux-os-builder`](https://github.com/Luux-Manchot/lyux-os-builder/wiki) pour le build/déploiement.
