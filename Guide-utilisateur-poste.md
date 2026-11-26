# 🚀 Guide utilisateur — poste LyuX

Guide orienté **utilisateur / enseignant / élève** pour le poste client LyuX.

> 📌 Source adaptée : `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` (sections poste/client).  
> Les sections **administration serveur** (Cockpit, LAM, GLPI admin, Traefik, Uptime Kuma, Docker...) vont sur [`lyux-server` wiki](https://github.com/Luux-Manchot/lyux-server/wiki).

---

## 1. 🔐 Connexion et profils

L'écran de connexion **SDDM** affiche identifiant + mot de passe (liste utilisateurs masquée).  
Les comptes sont gérés centralement (Samba-AD/LDAP) : **aucun état critique n'est stocké localement**.

> ℹ️ La gestion des comptes, groupes et réinitialisations de mot de passe se fait côté serveur/annuaire. Voir [wiki lyux-server](https://github.com/Luux-Manchot/lyux-server/wiki).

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

## 3. 🏫 Salles et postes

Les postes sont organisés par salle et profil pédagogique. Chaque salle peut disposer d'un poste enseignant et de postes élèves, avec les logiciels adaptés à la matière.

Exemples de profils :

| Profil | Usage typique | Logiciels clés |
|---|---|---|
| **NSI / Informatique** | Programmation, algorithmique, bases de données | Veyon, Python, VS Code, Thonny, GeoGebra, LibreOffice, SQLite Browser, Firefox |
| **Sciences / Physique-Chimie / SVT** | Expérimentation, modélisation, analyse | Veyon, Avogadro, Tracker, Audacity, LibreOffice Calc, Stellarium, PyMOL, GDM |

> La configuration précise des salles, postes et profils est gérée côté serveur/build. Voir [wiki lyux-server](https://github.com/Luux-Manchot/lyux-server/wiki) et [docs build `os-builder`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs).

---

## 4. 👨‍🏫 Supervision pédagogique (Veyon)

Veyon permet la gestion de classe.

| Fonction | Usage |
|---|---|
| 👀 **Vue mosaïque** | Visualisation temps réel des écrans élèves |
| 🔒 **Verrouillage écrans** | Pause / recentrer l'attention |
| 📺 **Démonstration** | Diffusion écran prof sur les postes élèves |
| 📁 **Partage fichiers** | Envoi/récupération de documents |
| ⏻ **Arrêt/redémarrage** | Action collective fin de séance |

> 🔑 Authentification RSA : clé publique sur postes élèves, clé privée uniquement sur poste enseignant (groupe `professeurs`).  
> Déploiement/config clés : [docs build `os-builder`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs).

---

## 5. 🆘 Signaler un problème

Utiliser [Application Report](Application-Report) (`lyux-report`) :

1. Le widget pré-remplit les infos machine/session.
2. Choisir une catégorie, décrire le problème, option capture d'écran.
3. Le ticket est envoyé à GLPI/API LyuX Control.

---

## 6. ❓ FAQ poste

### Mot de passe oublié ?
Réinitialisation par un administrateur / personnel habilité via l'annuaire (côté serveur).  
👉 [wiki lyux-server](https://github.com/Luux-Manchot/lyux-server/wiki)

### Clavier en QWERTY / mauvaise disposition ?
Postes configurés en AZERTY (`fr_FR.UTF-8`, `pc105 latin9`). Sélecteur disponible dans KDE et sur SDDM.

### L'élève peut installer des logiciels / modifier le système ?
Non. Pas de `sudo` pour les élèves, bureau KDE protégé par Kiosk.

### Le poste n'apparaît pas dans le parc ?
Vérifier connectivité API `:8000`, logs `/var/log/lyux-install.log` (live), et enrôlement `POST /api/v1/parc/enroll`.  
👉 [Créer un poste client](Creer-un-poste-client)

---

### Le PC n'affiche plus l'écran de connexion / impossible de se connecter ?
Console texte en `Ctrl+Alt+F2`, dépannage `root` : voir [Dépannage console & maintenance](Depannage-console-maintenance).

## 🔗 Voir aussi

- [Applications](Applications)
- [Créer un poste client](Creer-un-poste-client)
- [Logiciels et compatibilité](Logiciels-et-compatibilite)
- [wiki lyux-server](https://github.com/Luux-Manchot/lyux-server/wiki)
- [docs build `os-builder`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs)
