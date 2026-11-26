# 💾 Déploiement par image master & OOBE (modèle OEM)

> **Objectif** : mettre en service **200 à 500 postes** sans installation manuelle machine par machine.

---

## 🎯 Principe « zéro friction »

Le standard industriel utilisé par les constructeurs (OEM) et les déploiements Windows d'entreprise :

1. **Image disque master pré-construite** : Debian 13 (Trixie) + KDE Plasma + pilotes graphiques + outils scolaires, empaquetés en image (`.raw`, `.img`, `.vdi` ou Clonezilla).
2. **Écriture de l'image (1 à 2 min)** : par clé USB rapide ou multicast réseau (Clonezilla / FOG).
3. **Premier allumage (OOBE)** : l'assistant graphique se lance automatiquement — langue (Français AZERTY par défaut), détection du serveur, choix de la salle, « Terminer ».
4. **Prêt immédiat** : l'assistant s'éteint, l'écran de connexion SDDM apparaît, les comptes sont utilisables.

```mermaid
flowchart TD
    A["💾 Écriture de l'image master sur le SSD (1 min)"] --> B["🔌 1er allumage du PC"]
    B --> C["🖥️ Assistant OOBE (first-boot)"]
    C --> D["🌐 Détection du serveur LyuX"]
    C --> E["🏫 Choix de la salle et du profil"]
    D & E --> F["⚡ Liaison annuaire + montages réseau"]
    F --> G["👥 Écran de connexion SDDM prêt"]
```

---

## 🖱️ Variante « 3 clics » (assistant au premier allumage)

1. **Écriture disque (~1 min)** : l'image master est clonée sur le SSD (clé USB rapide ou multicast Clonezilla/FOG).
2. **Premier allumage** :
   - **Écran 1 — langue & clavier** : Français, clavier AZERTY par défaut.
   - **Écran 2 — serveur** : détection automatique de l'API LyuX (ou saisie manuelle).
   - **Écran 3 — salle** : choix de la salle dans le menu déroulant.
   - **« Terminer »**.
3. **Machine prête** : intégration au domaine (`realmd`/`SSSD`), nom d'hôte attribué automatiquement (ex. `<salle>-pcNN`), écran de connexion **SDDM**.

> 📌 La méthode en production est l'**ISO autonome** ([Créer un poste client](Creer-un-poste-client)) ; l'assistant *Calamares* est évalué comme variante (voir `os-builder/docs/ADR-001-ISO-SOCLE-PLASMA-PROFIL-SERVEUR.md` et `PLAN_CLIENT_UNIVERSEL_PROFILS_SERVEUR.md`).

---

## 🗂️ Salles et profils

Les salles, bâtiments et profils affectés sont **définis côté serveur** (catalogue des salles, profils de la salle) : l'image disque reste **générique** et ne contient aucun identifiant, adresse de serveur ou salle propre à un établissement.

- Poste enseignant : `<salle>-prof` → rôle **prof** (supervision, partages enseignants).
- Postes élèves : `<salle>-pcNN` → rôle **élève** (profil de la salle + verrouillage Kiosk).

---

## ⚙️ Service d'OOBE (`lyux-enrollment.service`)

Sur le disque du client, une unité systemd *one-shot* ne s'exécute qu'au **premier démarrage**, tant que le drapeau existe :

```ini
[Unit]
Description=LyuX First-Boot OOBE Setup (serveur, batiment, salle, compte admin)
After=network-online.target systemd-user-sessions.service
Before=display-manager.service sddm.service
Conflicts=getty@tty1.service
ConditionPathExists=/etc/lyux/first-boot.flag

[Service]
Type=oneshot
ExecStartPre=/bin/bash /opt/lyux/apps/enrollment/scripts/lyux-net-setup.sh
ExecStart=/usr/bin/xinit /bin/bash /opt/lyux/apps/enrollment/scripts/lyux-oobe-session.sh \
  /opt/lyux/apps/enrollment/src/oobe_gui.py -- :0 vt1 -nolisten tcp
StandardInput=tty
TTYPath=/dev/tty1

[Install]
WantedBy=multi-user.target
```

À la validation de l'assistant, `/etc/lyux/first-boot.flag` est supprimé : la machine redémarre ensuite directement sur l'environnement scolaire final.

> 🛠️ Pour relancer l'assistant (ré-enrôlement), voir [Dépannage console & maintenance](Depannage-console-maintenance).

---

## 🔗 Voir aussi

- [Créer un poste client](Creer-un-poste-client)
- [Application Enrollment](Application-Enrollment)
- [Déploiement en salle pilote](Deploiement-salle-pilote)
