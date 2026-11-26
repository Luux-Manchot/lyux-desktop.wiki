# 📊 Logiciels et compatibilité

Matrice des logiciels courants en lycée, leur statut sous Linux, et les alternatives retenues pour **LyuX**.

**Légende :** ✅ Natif Linux · 🌐 Navigateur · ☕ Multiplateforme · 🍷 Wine (à tester) · ❌ Windows uniquement

---

## 1. 📝 Bureautique & outils généraux

| Logiciel Windows | Statut | Solution LyuX | Remarques |
|---|:---:|---|---|
| Microsoft Office | ❌ | LibreOffice / OnlyOffice / Office 365 Web 🌐 | LibreOffice couvre ~95% des besoins |
| Microsoft Access | ❌ | LibreOffice Base / SQLite | Préférer SQLite/MariaDB en NSI/SNT |
| Adobe Acrobat Reader | ❌ | Okular / Evince | Okular : annotation PDF complète |
| Chrome / Edge | ✅ | Firefox ESR / Chromium | Profils gérés centralement |
| Lecteur vidéo/audio | ✅ | VLC, Audacity | Natifs, performants |

---

## 2. 🧮 Mathématiques & informatique (SNT, NSI)

| Logiciel Windows | Statut | Solution LyuX | Remarques |
|---|:---:|---|---|
| EduPython / IDLE | ❌ | Thonny / VS Code ✅ | Thonny plus pédagogique |
| GeoGebra | ✅ | GeoGebra Desktop / Web 🌐 | OK |
| Capytale / Basthon | 🌐 | Navigateur | Très utilisé en NSI |
| Xcas / Scilab / Octave | ✅ | Paquets Debian natifs | Stables |
| Cisco Packet Tracer | ✅ | Client Linux officiel | Compte Cisco NetAcad requis |
| Filius / MathGraph32 | ☕ | OpenJDK | Fonctionne sans modif |

---

## 3. 🔬 Physique-Chimie & SVT

| Logiciel Windows | Statut | Solution LyuX | Remarques |
|---|:---:|---|---|
| Pymecavideo / Tracker | ✅/☕ | Natif ou Java | Analyse vidéo |
| Avogadro / Stellarium / Jmol | ✅ | Paquets Debian natifs | Bonne compatibilité 3D |
| QGIS | ✅ | Paquet natif SIG | Standard industrie |
| Régressi | 🍷 | Wine (test) | Résultats variables |
| Sysam / Orphy / LatisPro | ❌ | Postes Windows dédiés aux paillasses | ⚠️ Pilotes USB propriétaires absents sous Linux |

---

## 4. ⚙️ Sciences de l'ingénieur & STI2D

> ⚠️ **Stratégie mixte** : Linux majoritaire, Windows/VDI pour salles spécialisées.

| Logiciel | Statut | Stratégie recommandée |
|---|:---:|---|
| SolidWorks / Inventor / CATIA | ❌ | Salle Windows conservée ou VDI GPU ; FreeCAD/Onshape pour initiation |
| KiCad | ✅ | Remplace Proteus/Multisim pour électronique |
| FreeCAD / Blender | ✅ | Natifs |
| Cura / PrusaSlicer | ✅ | Impression 3D native |
| TIA Portal / Automgen | ❌ | Postes Windows dédiés aux bancs d'essai |

---

## 🔗 Source

- 📌 Page **source unique** — l'ancien `docs/logiciels-compatibilite.md` du repo a été migré ici.
- Équivalences appliquées par les profils serveur : voir aussi [`lyux-server` wiki](https://github.com/Luux-Manchot/lyux-server/wiki).
