# 🚀 Déploiement en salle pilote

Procédure pour déployer **LyuX** sur une première salle pilote (ex. *Salle Informatique*) avant d'étendre la migration à tout l'établissement.

> 🧩 **Contexte** : la méthode actuelle est l'**ISO autonome** décrite dans [Créer un poste client](Creer-un-poste-client). Ce guide couvre l'**organisation** d'un déploiement en salle : préparation, enrôlement, validation.

---

## 📋 Checklist avant déploiement

- [ ] **Inventaire** des logiciels et périphériques (imprimantes, TNI/vidéoprojecteur) de la salle → voir [Logiciels et compatibilité](Logiciels-et-compatibilite).
- [ ] **Sauvegarde** complète des postes existants (ou création d'une image disque de repli / rollback).
- [ ] **Réseau** : prise murale RJ45 fonctionnelle, bail DHCP attribué, serveur LyuX joignable.
- [ ] **Salles et bâtiments** déclarés côté serveur (les bâtiments et salles de l'assistant viennent du serveur).
- [ ] **Code d'enrôlement OTP** généré sur l'API serveur :
  ```bash
  curl -X POST http://<serveur>:8000/api/v1/enroll/generate-otp \
    -H "Content-Type: application/json" \
    -d '{"admin_user": "<compte_admin>", "room_id": "B204"}'
  ```

---

## 🛠️ Déroulement de l'installation

### 1. Poste enseignant

1. Démarrer le poste sur la clé USB d'installation (touche `F12` / `F11`).
2. L'assistant se lance automatiquement ([détail des écrans](Creer-un-poste-client)).
3. Indiquer l'adresse du serveur, saisir le code OTP, choisir la salle.
4. Cocher **« Poste Enseignant »** (installe le profil de supervision Veyon Master).
5. Le poste applique son profil et redémarre.

### 2. Postes élèves

1. Démarrer sur la clé USB (ou installation en réseau PXE).
2. Saisir le **même code OTP** (valable pour toute la salle).
3. Laisser la numérotation automatique attribuer les noms de postes.
4. Le profil de la salle et le verrouillage Kiosk s'appliquent automatiquement.

---

## 🧪 Validation post-déploiement

1. **Authentification** : se connecter avec un compte **élève** → vérifier l'ouverture de `welcome` et la présence de `~/Espace_Personnel` ; avec un compte **prof** → vérifier l'accès à la supervision et aux partages enseignants.
2. **Supervision** : depuis le poste prof, vérifier que les écrans des élèves sont visibles en temps réel, puis tester le verrouillage général.
3. **Impression & TNI** : impression de test vers l'imprimante réseau, interactivité du vidéoprojecteur / écran tactile.
4. **Signalement** : ouvrir `report` sur un poste élève, envoyer un rapport de test et vérifier sa création dans l'outil de ticketing.
5. **Parc** : le poste doit apparaître dans le parc côté serveur (bâtiment + salle corrects) → voir [Créer un poste client](Creer-un-poste-client).

---

## 🔗 Voir aussi

- [Créer un poste client](Creer-un-poste-client)
- [Logiciels et compatibilité](Logiciels-et-compatibilite)
- [Déploiement image master & OOBE](Deploiement-image-master-OOBE)
- [Dépannage console & maintenance](Depannage-console-maintenance)
