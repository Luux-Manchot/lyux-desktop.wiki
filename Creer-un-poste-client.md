# 🛠️ Créer un poste client LyuX

Procédure opérateur : **du démarrage ISO au poste installé et vérifié**.

> 🏗️ Pour **construire l'ISO** : [`os-builder/docs/METHODE_BUILD_CLIENT.md`](https://github.com/Luux-Manchot/lyux-os-builder/blob/master/docs/METHODE_BUILD_CLIENT.md) et [`GUIDE_NOUVELLE_METHODE_BUILD_ISO_ET_THEMES.md`](https://github.com/Luux-Manchot/lyux-os-builder/blob/master/docs/GUIDE_NOUVELLE_METHODE_BUILD_ISO_ET_THEMES.md)  
> 📌 Cette page est la **source unique** (l'ancien `docs/COMMENT_CREER_UN_POSTE.md` du repo a été migré ici).

---

## 0. ✅ Prérequis

- **Serveur LyuX allumé** et API joignable :
  ```bash
  curl http://192.168.10.1:8000/api/v1/parc/status
  ```
  > Sans serveur, l'installateur refuse de continuer (bâtiments/salles viennent du serveur).
- ISO `lyux-client-autonomous-installer.iso`.
- Machine cible avec disque vierge, boot BIOS ou UEFI.

---

## 1. 💿 Démarrer l'installateur

1. Démarrer la machine sur l'ISO.
2. L'installateur se lance automatiquement sur `/dev/tty1` via `lyux-installer.service` (repli `/root/.profile`).

---

## 2. 🧭 Assistant d'installation

| Étape | Ce qui se passe | Action |
|---|---|---|
| 1️⃣ Bienvenue | Message d'accueil | Entrée |
| 2️⃣ Serveur central | Probe IP `192.168.10.0/24` + `GET /api/v1/parc/status` | Vérifier IP, Entrée |
| 3️⃣ Bâtiment | `GET /api/v1/buildings` | Choisir |
| 4️⃣ Salle | `GET /api/v1/rooms` | Choisir |
| 5️⃣ Nom du poste | `GET /api/v1/enroll/suggest-hostname?room_id=<id>` | Accepter / modifier |
| 6️⃣ Réseau | DHCP ou IP statique | En statique : IP, `/24`, passerelle, DNS |
| 7️⃣ Disque | Liste des disques | Choisir cible (**effacement total**) |
| 8️⃣ Récapitulatif | Résumé | Confirmer |

---

## 3. ⚙️ Ce que fait le déploiement

1. **Partitionnement MBR** (`parted`) + partition **ext4** label `LYUX_ROOT`.
2. **Extraction SquashFS** (`unsquashfs`) — recherche dans l'ordre : `/run/live/medium/live/filesystem.squashfs`, `/live/…`, `/cdrom/live/…`, `/opt/lyux/lyux-master.squashfs`.
3. **Config système** : hostname, `/etc/hosts`, `/etc/fstab`, réseau, `RESUME=none`.
4. **Métadonnées** :
   - `/etc/lyux/enrollment.json`
   - `/etc/lyux/version`
   - `/etc/os-release` (`NAME="LyuX Client OS"`)
   - `/usr/local/bin/lyux-info`
5. **GRUB** (`grub-install --target=i386-pc`), UUID racine, `graphical.target`, SDDM.
6. **Enrôlement serveur** : `POST /api/v1/parc/enroll`.
7. **Extinction** de la machine.

---

## 4. 🔍 Vérifications après installation

Retirer l'ISO, redémarrer, puis :

```bash
lyux-info
hostnamectl
ip a
systemctl status sddm
systemctl list-timers   # lyux-app-sync.timer, lyux-storage-manager.timer
ls -l /home              # liens vers /srv/samba/homes/<user>
```

**Côté serveur** : le poste doit apparaître dans le parc avec le bon bâtiment/salle.

**Côté graphique** : KDE Plasma verrouillé (Discover masqué), lanceurs *Ma Classe* et *Casiers d'échange & Devoirs* dans Dolphin, liste utilisateurs masquée sur SDDM.

---

## 5. 🧯 Dépannage rapide

| Symptôme | Cause probable | Action |
|---|---|---|
| Boucle « serveur introuvable » | API `:8000` inaccessible / IP probe incorrecte | Vérifier serveur + réseau `192.168.10.0/24` |
| « Aucun fichier SquashFS trouvé » | ISO mal construite | Rebuild : `build-autonomous-iso.sh` puis `create-overlay-iso.sh` **dans cet ordre** |
| « unsquashfs introuvable » | Overlay incomplet | Vérifier `zz-installer.squashfs` |
| Ne boot pas | GRUB/UUID erroné | Vérifier `/var/log/lyux-install.log` (live) |
| Absent du parc | Enrôlement échoué | Vérifier log install + connectivité `:8000` |

---

## 📌 Notes « à corriger dans le code »

- `lyux-installer.sh` écrit `LYUX_BASE="Debian GNU/Linux 13 (Trixie)"` alors que le guide de build annonce Debian 12 **Bookworm** : aligner les deux avant la prochaine release.
- Les mots de passe présents dans `capture-master.sh` et les anciens scripts de test doivent être remplacés par des variables d'environnement ou un coffre Ansible Vault.

---

## 🔗 Voir aussi

- [Guide utilisateur poste](Guide-utilisateur-poste)
- [Application Enrollment](Application-Enrollment) *(ancien flux)*
- [Déploiement en salle pilote](Deploiement-salle-pilote)
- [Déploiement image master & OOBE](Deploiement-image-master-OOBE)
- Docs build : [`os-builder/docs/`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs)
