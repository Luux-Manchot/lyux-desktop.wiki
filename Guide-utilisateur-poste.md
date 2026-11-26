# 🚀 Guide utilisateur — poste LyuX

Guide orienté **utilisateur / enseignant / élève** pour le poste client LyuX.

> 📌 Source adaptée : `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` (sections poste/client).  
> Les sections **administration serveur** (Cockpit, LAM, GLPI admin, Traefik, Uptime Kuma, Docker...) vont sur [`lyux-server` wiki](https://github.com/Luux-Manchot/lyux-server/wiki).

---

## 1. 🔐 Connexion et profils

L'écran de connexion **SDDM** affiche identifiant + mot de passe (liste utilisateurs masquée).  
Les comptes sont gérés centralement (Samba-AD/LDAP) : **aucun état critique n'est stocké localement**.

### Comptes de test (lab uniquement)

> ⚠️ **Lab/test uniquement — ne pas utiliser en production.**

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

---

## 2. 🖥️ Bureau et espaces de travail

Après connexion (**KDE Plasma X11**) :

| Espace | Chemin | Description |
|---|---|---|
| 📁 **Espace personnel** | `~/Espace_Personnel` | Dossier réseau privé, monté automatiquement (pam_mount), suit l'utilisateur |
| 🏫 **Partages de classe** | `~/Partages_Classes/<Classe>` | Partages pédagogiques par classe |
| 📤 **Distribution** | `.../Distribution/` | Lecture seule élèves, écriture prof (sujets/TP) |
| 📥 **Dépôt devoirs** | `.../Depot_Devoirs/` | Dépôt élève avec ACL + sticky bit `1773` (pas de lecture/modif/suppression des devoirs des autres) |

💡 Au premier démarrage, [Application Welcome](Application-Welcome) guide l'utilisateur selon son rôle.

---

## 3. 🏫 Salles pilotes

### Salle B204 — NSI / Informatique

| Poste | Rôle | Logiciels clés |
|---|---|---|
| `b204-prof` | Enseignant | Veyon Master, Python 3.12, VS Code, Thonny, GeoGebra, LibreOffice |
| `b204-pc01`, `b204-pc02` | Élèves | Veyon Service, Thonny, VS Code, Idle, Turtle, SQLite Browser, Firefox |

### Salle S102 — Sciences / Physique-Chimie & SVT

| Poste | Rôle | Logiciels clés |
|---|---|---|
| `s102-prof` | Enseignant | Veyon Master, Avogadro, Tracker, Audacity, LibreOffice Calc |
| `s102-pc01`, `s102-pc02` | Élèves | Veyon Service, Avogadro, Tracker, Stellarium, PyMOL, GDM |

---

## 4. 👨‍🏫 Supervision pédagogique (Veyon)

Veyon remplace les solutions propriétaires de gestion de classe.

| Fonction | Usage |
|---|---|
| 👀 **Vue mosaïque** | Visualisation temps réel des écrans élèves |
| 🔒 **Verrouillage écrans** | Pause / recentrer l'attention |
| 📺 **Démonstration** | Diffusion écran prof sur les postes élèves |
| 📁 **Partage fichiers** | Envoi/récupération de documents |
| ⏻ **Arrêt/redémarrage** | Action collective fin de séance |

> 🔑 Authentification RSA : clé publique sur postes élèves, clé privée uniquement sur poste enseignant (groupe `professeurs`).  
> Déploiement/config clés : [wiki lyux-os-builder](https://github.com/Luux-Manchot/lyux-os-builder/wiki).

---

## 5. 🆘 Signaler un problème

Utiliser [Application Report](Application-Report) (`lyux-report`) :

1. Le widget pré-remplit les infos machine/session.
2. Choisir une catégorie, décrire le problème, option capture d'écran.
3. Le ticket est envoyé à GLPI/API LyuX Control.

---

## 6. 🧪 Démarrage rapide (lab Windows / démo)

```powershell
# Depuis la racine du workspace
lyux-desktop\applications\Lancer-LyuX.bat
# ou
.\lyux-desktop\applications\lancer-lyux.ps1
```

Le portail/hub de démo s'ouvre sur `http://localhost:8000`.

> Pour le lab VM (VirtualBox/Vagrant/scripts), voir [wiki lyux-os-builder](https://github.com/Luux-Manchot/lyux-os-builder/wiki).

---

## 7. ❓ FAQ poste

### Élève a oublié son mot de passe ?
Réinitialisation par enseignant autorisé / Vie Scolaire / admin via LAM (côté serveur).  
👉 [wiki lyux-server](https://github.com/Luux-Manchot/lyux-server/wiki)

### Clavier en QWERTY / mauvaise disposition ?
Postes configurés en AZERTY (`fr_FR.UTF-8`, `pc105 latin9`). Sélecteur disponible dans KDE et sur SDDM.

### L'élève peut installer des logiciels / modifier le système ?
Non. Pas de `sudo` pour les élèves, bureau KDE protégé par Kiosk.

### Le poste n'apparaît pas dans le parc ?
Vérifier connectivité API `:8000`, logs `/var/log/lyux-install.log` (live), et enrôlement `POST /api/v1/parc/enroll`.  
👉 [Créer un poste client](Creer-un-poste-client)

---

## 🔗 Voir aussi

- [Applications](Applications)
- [Créer un poste client](Creer-un-poste-client)
- [Logiciels et compatibilité](Logiciels-et-compatibilite)
- [wiki lyux-server](https://github.com/Luux-Manchot/lyux-server/wiki)
- [wiki lyux-os-builder](https://github.com/Luux-Manchot/lyux-os-builder/wiki)
