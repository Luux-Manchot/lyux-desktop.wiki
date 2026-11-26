# Créer un poste client LyuX

Procédure opérateur : de l'ISO au poste installé et vérifié.

> Pour **construire l'ISO**, voir le wiki [`lyux-os-builder`](https://github.com/Luux-Manchot/lyux-os-builder/wiki) (source repo : `os-builder/docs/METHODE_BUILD_CLIENT.md` / `lyux-desktop/docs/METHODE_BUILD_CLIENT.md` à migrer).

## 0. Prérequis

- **Serveur LyuX allumé** et API joignable : `curl http://192.168.10.1:8000/api/v1/parc/status`. Sans lui, l'installateur refuse de continuer (bâtiments/salles viennent du serveur).
- Une ISO `lyux-client-autonomous-installer.iso` (artefact build).
- Une VM (VirtualBox/Vagrant) ou machine physique, disque vierge, boot BIOS ou UEFI.

## 1. Démarrer l'installateur

1. Créer la VM : 2 Go RAM, 2 vCPU, disque >= 25 Go.
2. Attacher l'ISO comme lecteur optique, démarrer.
3. L'installateur se lance automatiquement sur `/dev/tty1` via `lyux-installer.service` (repli `/root/.profile`). Pas de menu manuel : boot direct.

## 2. Assistant d'installation

| Étape | Ce qui se passe | Action |
|---|---|---|
| 1. Bienvenue | Message d'accueil | Entrée |
| 2. Serveur central | Probe IP sur `192.168.10.0/24` puis `GET /api/v1/parc/status` | Vérifier l'IP, Entrée ; reboucle si échec |
| 3. Bâtiment | `GET /api/v1/buildings` | Choisir |
| 4. Salle | `GET /api/v1/rooms` | Choisir |
| 5. Nom du poste | `GET /api/v1/enroll/suggest-hostname?room_id=<id>` | Accepter ou modifier |
| 6. Réseau | DHCP ou IP statique | En statique : IP, masque `/24`, passerelle = serveur, DNS = serveur + `1.1.1.1` |
| 7. Disque | Liste des disques | Choisir la cible (**contenu effacé**) |
| 8. Récapitulatif | Résumé | Confirmer |

## 3. Ce que fait le déploiement

1. Table de partitions **MBR** (`parted`), partition **ext4** unique label `LYUX_ROOT`.
2. Recherche SquashFS (`/run/live/medium/live/filesystem.squashfs`, `/live/...`, `/cdrom/live/...`, `/opt/lyux/lyux-master.squashfs`) puis extraction `unsquashfs`.
3. Configuration système : hostname, `/etc/hosts`, `/etc/fstab`, réseau, nettoyage services VM capture, `RESUME=none`.
4. Métadonnées :
   - `/etc/lyux/enrollment.json` (hostname, bâtiment, salle, IP serveur, mode réseau, IP, date)
   - `/etc/lyux/version` (`LYUX_VERSION`, `LYUX_BUILD`, `LYUX_EDITION=Client`, base Debian)
   - `/etc/os-release` personnalisé (`NAME="LyuX Client OS"`)
   - `/usr/local/bin/lyux-info`
5. Installation **GRUB** (`grub-install --target=i386-pc`), UUID racine, `graphical.target`, SDDM.
6. Notification serveur : `POST /api/v1/parc/enroll`.
7. Écran final puis extinction.

## 4. Vérifications après installation

Retirer l'ISO, redémarrer, puis sur le poste :

```bash
lyux-info
hostnamectl
ip a
systemctl status sddm
systemctl list-timers   # lyux-app-sync.timer, lyux-storage-manager.timer
ls -l /home              # liens vers /srv/samba/homes/<user>
```

Côté serveur : le poste doit apparaître dans le parc avec le bon bâtiment/salle (API `/api/v1/parc` ou interface admin).

Vérifications graphiques : KDE Plasma verrouillé (Discover masqué), lanceurs *Ma Classe* et *Casiers d'échange & Devoirs* dans Dolphin, liste utilisateurs masquée sur SDDM.

## 5. Dépannage rapide

| Symptôme | Cause probable | Action |
|---|---|---|
| Boucle « serveur introuvable » | API `:8000` inaccessible / IP probe incorrecte | Vérifier serveur et réseau `192.168.10.0/24` |
| « Aucun fichier SquashFS trouvé » | ISO mal construite | Relancer `build-autonomous-iso.sh` puis `create-overlay-iso.sh` **dans cet ordre** |
| « unsquashfs introuvable » | Overlay incomplet | Vérifier `zz-installer.squashfs` dans le build ISO |
| Poste ne boot pas | GRUB/UUID racine erroné | Vérifier `/var/log/lyux-install.log` (live), réinstaller |
| Poste absent du parc | `POST /api/v1/parc/enroll` échoué | Vérifier log install et connectivité `:8000` |

## 6. Points de vigilance (issus du doc source)

- `lyux-installer.sh` a historiquement contenu un `LYUX_BASE` pouvant diverger du README build (Debian 12/13) : aligner avant release.
- Aucun secret en dur dans les scripts de build/capture ; utiliser variables d'environnement ou coffre (Ansible Vault).

## Source

- Repo : [`lyux-desktop/docs/COMMENT_CREER_UN_POSTE.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/docs/COMMENT_CREER_UN_POSTE.md)
