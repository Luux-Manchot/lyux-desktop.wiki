# 🛠️ Dépannage console & maintenance (TTY)

Procédure à utiliser quand **le poste ne se connecte plus** : écran de connexion absent, session figée, serveur injoignable, changement d'IP du serveur, ou besoin d'un accès `root` local.

> **Source** : version à jour et corrigée de [`os-builder/docs/GUIDE_CLES_MAINTENANCE_ADMIN.md`](https://github.com/Luux-Manchot/lyux-os-builder/blob/master/docs/GUIDE_CLES_MAINTENANCE_ADMIN.md) (issue `lyux-os-builder#17`).  
> **Code concerné** : [`applications/enrollment/src/maintenance.py`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/applications/enrollment/src/maintenance.py) — c'est pour cela que la page vit ici.

---

## 1. 🖥️ Ouvrir une console texte (TTY)

Sur l'écran de connexion SDDM ou depuis une session figée :

| Raccourci | Effet |
|---|---|
| `Ctrl + Alt + F1` | Retour à l'interface graphique (SDDM) |
| `Ctrl + Alt + F2` (ou `F3`) | Console texte → saisir **`root`** + le mot de passe `root` défini à l'installation |

> ℹ️ Si la console graphique ne redémarre pas : `systemctl restart sddm`.

---

## 2. ✅ Vérifier le réseau et joindre le serveur

```bash
ip -br addr
curl -s http://<IP_SERVEUR>:8000/health
```

- Pas de lien ? Vérifier le câble/DHCP (`dhclient <interface>`) ou poser une IP statique temporaire.
- Le serveur a changé d'IP ? Passer à l'étape 3.

---

## 3. 🔄 Changer l'IP du serveur et relancer l'enrôlement

> ⚠️ **Chemin corrigé** : le flag est `/etc/lyux/first-boot.flag` (pas `first-boot-pending`), comme l'attendent `lyux-enrollment.service` et `enrollment_client.py`.

### 3.1 Mettre à jour l'adresse du serveur

```bash
python3 - << 'EOF'
import json
from pathlib import Path

state_file = Path("/var/lib/lyux/enrollment-state.json")
data = json.loads(state_file.read_text(encoding="utf-8")) if state_file.exists() else {}
data["server_url"] = "http://<IP_SERVEUR>:8000"
data["state"] = "pending"
state_file.parent.mkdir(parents=True, exist_ok=True)
state_file.write_text(json.dumps(data, indent=2), encoding="utf-8")
EOF
```

### 3.2 Déclencher le ré-enrôlement (OOBE)

```bash
echo "reenroll" > /etc/lyux/first-boot.flag
systemctl restart lyux-enrollment.service
```

> 💡 C'est exactement ce que fait `maintenance.trigger_reenroll()` : écrit `reenroll` dans `/etc/lyux/first-boot.flag` + `state=pending` dans l'état, puis le service repart automatiquement (`ConditionPathExists=/etc/lyux/first-boot.flag`).

---

## 4. 🩹 Restaurer le profil de secours (échec de mise à jour)

```bash
PYTHONPATH=/opt/lyux/apps/enrollment/src python3 -c "from profile_manifest import rollback_profile; print(rollback_profile())"
cat /var/log/lyux-maintenance.log
```

---

## 5. 🔑 Clés de maintenance administrateur (choix)

Comparatif des modes d'ouverture du mode maintenance local :

| Option | Matériel | Sécurité (anti-clonage) | Usage recommandé |
|---|---|---|---|
| 🛡️ **Clé FIDO2 / U2F** *(recommandé)* | 2× YubiKey / Nitrokey FIDO2 / SoloKey | **Très élevée** : clé privée non exportable, défi signé par la puce | Déverrouillage physique infalsifiable (`pam_u2f`, `libfido2`) |
| 💾 **Clé USB signée** *(économique)* | 2× clés USB 8–16 Go | **Moyenne** : jeton signé Ed25519 copiable si lu par un tiers | Maintenance ponctuelle (débrancher après usage) ou combinée à un PIN |
| 🔑 **Mot de passe admin local** | Aucun | Selon robustesse (PBKDF2 200k itérations) | Sans gestion de matériel |

### Recommandation « 2 clés »

- Budget (~25–55 €/clé) : **2 clés FIDO2** → 1 principale technicien + 1 secours conservée en lieu sûr.
- Sans budget FIDO2 : **2 clés USB** formatées `ext4`/`vfat` avec **fichier de jeton signé** (jamais un simple fichier texte ou un label de partition) + identifiant matériel `udev` (`ID_SERIAL_SHORT`).
- ⚠️ Ne **jamais** laisser la clé USB de maintenance branchée sur un poste élève.

> L'état des clés est stocké dans `/etc/lyux/maintenance-keys.json` (`configure_root_only_access` : PIN admin PBKDF2, compte local `root`, verrouillage des comptes temporaires `lyux-admin` / `invite`).

---

## 6. 📁 Fichiers & commandes de référence

| Élément | Chemin / commande |
|---|---|
| Drapeau ré-enrôlement | `/etc/lyux/first-boot.flag` |
| État d'enrôlement | `/var/lib/lyux/enrollment-state.json` |
| Clés / PIN de maintenance | `/etc/lyux/maintenance-keys.json` |
| Journal de maintenance | `/var/log/lyux-maintenance.log` |
| Profil actif / sauvegarde | `/var/lib/lyux/active-profile` · `/var/lib/lyux/backup-profile` |
| Service d'enrôlement | `lyux-enrollment.service` (restart si `first-boot.flag` présent) |
| Retour graphique | `Ctrl + Alt + F1` ou `systemctl restart sddm` |

---

## 7. ❓ Cas fréquents

| Symptôme | Action |
|---|---|
| SDDM ne démarre plus | `Ctrl+Alt+F2` → `systemctl restart sddm` → journal `journalctl -b -u sddm` |
| Poste ne voit plus le serveur (IP changée) | Étapes 2 et 3 ci-dessus |
| Mise à jour du profil a cassé le poste | Étape 4 (rollback) + journal maintenance |
| Pas d'accès `root` / comptes bloqués | Compte local `root` (password OOBE ≥ 8 car.) ; maintenance via clé/PIN |
| Retour à l'installation OOBE | `echo "reenroll" > /etc/lyux/first-boot.flag` puis `systemctl restart lyux-enrollment.service` |

---

## 🔗 Voir aussi

- [Guide utilisateur poste](Guide-utilisateur-poste)
- [Créer un poste client](Creer-un-poste-client)
- [Application Enrollment](Application-Enrollment)
- Source repo : [`os-builder/docs/GUIDE_CLES_MAINTENANCE_ADMIN.md`](https://github.com/Luux-Manchot/lyux-os-builder/blob/master/docs/GUIDE_CLES_MAINTENANCE_ADMIN.md)
