# Application Station

> **Station de travail / suite interactive de démonstration LyuX (PyQt6).**

`station` fournit une interface graphique de test/démo pour valider rapidement des scénarios lycée sans déployer une VM complète.

## Ce que l'app permet de simuler

1. **Écran de connexion (Display Manager)** : sélection rapide de profil (Élèves 1G1 B204, 1G2 S102, Enseignants, Vie Scolaire, Direction).
2. **Bureau LyuX (style KDE Plasma verrouillé)** : barre des tâches, menu, indicateurs, espace personnel réseau simulé, partages de classes.
3. **Console enseignant (Veyon)** : vue mosaïque, verrouillage écrans, réinitialisation mot de passe élève express.
4. **Widget Helpdesk (`lyux-report`)** : création de ticket avec capture.
5. **Enrôlement express nouveau PC** : attribution salle, hostname automatique, profil matière.

## Lancement local

```bash
cd lyux-desktop/applications/station
pip install -r requirements.txt
python src/main.py
```

## Notes

- C'est un outil de **simulation/démo/test rapide** ; il ne remplace pas la validation sur VM/poste réel.
- Les identifiants/mots de passe de démo doivent rester confinés au lab/test.

## Source

- Repo : [`lyux-desktop/applications/station`](https://github.com/Luux-Manchot/lyux-desktop/tree/dev/applications/station)
