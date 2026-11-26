# Guide utilisateur — poste LyuX

Guide orienté **utilisateur/enseignant/élève** pour le poste client LyuX. 

> Source adaptée : `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` (sections poste/client). Les sections administration serveur (Cockpit, LAM, GLPI admin, Traefik, Uptime Kuma, Docker, etc.) doivent aller dans le wiki [`lyux-server`](https://github.com/Luux-Manchot/lyux-server/wiki).

## 1. Connexion et profils

L'écran de connexion SDDM affiche uniquement identifiant + mot de passe (liste utilisateurs masquée). Les comptes sont gérés centralement (Samba-AD/LDAP) ; le poste ne stocke pas l'état critique.

### Comptes de test (lab uniquement)

> ⚠️ Identifiants de **lab/test**. Ne pas utiliser en production.

| Utilisateur | Login | Mot de passe | Rôle / salle |
|---|---|---|---|
| Lucas Martin | `lucas.martin` | `Eleve2026!` | Élève 1G1 NSI (B204) |
| Emma Bernard | `emma.bernard` | `Eleve2026!` | Élève 1G1 NSI (B204) |
| Hugo Dubois | `hugo.dubois` | `Eleve2026!` | Élève 1G2 Sciences (S102) |
| Léa Thomas | `lea.thomas` | `Eleve2026!` | Élève 1G2 Sciences (S102) |
| M. Thomas Durand | `thomas.durand` | `Prof2026!` | Enseignant NSI (B204) |
| Mme Sophie Leroy | `sophie.leroy` | `Prof2026!` | Enseignante Sciences (S102) |
| Claire Fontaine | `claire.viesco` | `VieSco2026!` | Vie Scolaire |
| Administrateur IT | `lyux-admin` | `LyuxAdmin2026!` | Admin système |

## 2. Bureau et espaces de travail

Après connexion (KDE Plasma X11) :

- **`~/Espace_Personnel`** : dossier personnel réseau, monté automatiquement à la session (pam_mount). Suit l'utilisateur sur les postes du lycée.
- **`~/Partages_Classes/<Classe>`** :
  - `Distribution/` : lecture seule élèves, écriture prof (sujets/TP).
  - `Depot_Devoirs/` : dépôt élève avec permissions strictes (POSIX ACL + sticky bit `1773`) : un élève ne peut pas voir/modifier/supprimer les devoirs des autres.

Voir aussi [Applications](Applications) pour l'assistant Welcome au premier démarrage.

## 3. Salles pilotes

### B204 — NSI / Informatique

- Poste prof `b204-prof` : Veyon Master, Python 3.12, VS Code, Thonny, GeoGebra, LibreOffice.
- Postes élèves `b204-pc01`, `b204-pc02` : Veyon Service, Thonny, VS Code, Idle, Turtle, SQLite Browser, Firefox.

### S102 — Sciences / Physique-Chimie & SVT

- Poste prof `s102-prof` : Veyon Master, Avogadro, Tracker, Audacity, LibreOffice Calc.
- Postes élèves `s102-pc01`, `s102-pc02` : Veyon Service, Avogadro, Tracker, Stellarium, PyMOL, GDM.

## 4. Supervision pédagogique (Veyon)

Veyon permet la gestion de classe :

- **Authentification RSA** : clé publique sur postes élèves ; clé privée uniquement sur poste enseignant (groupe `professeurs`).
- **Fonctions** : vue mosaïque temps réel, verrouillage écrans, démonstration écran prof, partage/récupération de fichiers, arrêt/redémarrage collectif.

> La configuration/déploiement des clés Veyon est côté build/Ansible : voir wiki [`lyux-os-builder`](https://github.com/Luux-Manchot/lyux-os-builder/wiki).

## 5. Signaler un problème

Utiliser [Application Report](Application-Report) (`lyux-report`) depuis le bureau :

1. Le widget pré-remplit les infos machine/session.
2. Choisir catégorie, décrire le problème, option capture d'écran.
3. Le ticket est envoyé à GLPI/API LyuX Control.

## 6. Démarrage rapide (lab Windows / démo)

Depuis la racine du workspace/projet :

1. Lancer `lyux-desktop/applications/Lancer-LyuX.bat` (ou `lancer-lyux.ps1`).
2. Le portail/hub de démo s'ouvre sur `http://localhost:8000`.

Pour le lab VM (déploiement VirtualBox/Vagrant, scripts de test), voir wiki [`lyux-os-builder`](https://github.com/Luux-Manchot/lyux-os-builder/wiki).

## 7. FAQ poste

### Élève a oublié son mot de passe ?

Réinitialisation par un enseignant autorisé / Vie Scolaire / admin via l'outil d'annuaire (LAM, côté serveur). Voir wiki [`lyux-server`](https://github.com/Luux-Manchot/lyux-server/wiki).

### Clavier en QWERTY / disposition ?

Postes configurés en AZERTY (`fr_FR.UTF-8`, `pc105 latin9`). Sélecteur de disposition disponible dans la barre KDE et sur SDDM.

### L'élève peut installer des logiciels / modifier le système ?

Non. Pas de `sudo` pour les élèves, bureau KDE protégé par Kiosk.

### Le poste n'apparaît pas dans le parc ?

Vérifier connectivité API `:8000`, logs install (`/var/log/lyux-install.log` sur live), et enrôlement `POST /api/v1/parc/enroll`. Voir [Créer un poste client](Creer-un-poste-client).

## Source

- Adapté de : `.github/docs/GUIDE_UTILISATEUR_COMPLET.md`
- À scinder définitivement : parties serveur -> `lyux-server` wiki ; parties build/lab VM -> `lyux-os-builder` wiki.
