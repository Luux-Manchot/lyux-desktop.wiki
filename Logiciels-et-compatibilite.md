# Logiciels et compatibilité

Matrice des logiciels courants en lycée, statut sous Linux, et alternatives retenues pour LyuX.

**Légende :** ✅ Natif Linux · 🌐 Navigateur · ☕ Multiplateforme (Java/Qt/Python) · 🍷 Wine (à tester) · ❌ Windows uniquement

## 1. Bureautique & outils généraux

| Logiciel Windows | Statut | Solution LyuX | Remarques |
|---|:---:|---|---|
| Microsoft Office (Word, Excel, PowerPoint) | ❌ | LibreOffice / OnlyOffice ou Office 365 Web 🌐 | LibreOffice couvre ~95% des besoins. |
| Microsoft Access | ❌ | LibreOffice Base / SQLite | Pour NSI/SNT, préférer SQLite/MariaDB. |
| Adobe Acrobat Reader | ❌ | Okular / Evince | Okular supporte l'annotation PDF. |
| Navigateurs (Chrome, Edge) | ✅ | Firefox ESR / Chromium | Profils gérés centralement. |
| Lecteur vidéo/audio | ✅ | VLC, Audacity | Natifs. |

## 2. Mathématiques & informatique (SNT, NSI)

| Logiciel Windows | Statut | Solution LyuX | Remarques |
|---|:---:|---|---|
| EduPython / IDLE | ❌ | Thonny / VS Code ✅ | Thonny plus pédagogique. |
| GeoGebra | ✅ | GeoGebra Desktop ou Web 🌐 | OK. |
| Capytale / Basthon | 🌐 | Navigateur | Usage NSI. |
| Xcas / Scilab / Octave | ✅ | Paquets Debian natifs | Stables. |
| Cisco Packet Tracer | ✅ | Client Linux officiel | Compte Cisco NetAcad requis. |
| Filius / MathGraph32 | ☕ | OpenJDK | Fonctionne sans modif. |

## 3. Physique-Chimie & SVT

| Logiciel Windows | Statut | Solution LyuX | Remarques |
|---|:---:|---|---|
| Pymecavideo / Tracker | ✅/☕ | Natif ou Java | Analyse vidéo. |
| Avogadro / Stellarium / Jmol | ✅ | Paquets Debian natifs | Bonne compatibilité 3D. |
| QGIS | ✅ | Paquet natif SIG | Standard industrie. |
| Régressi | 🍷 | Wine (test) | Résultats variables. |
| Pilotes acquisition (Sysam, Orphy, LatisPro) | ❌ | Postes Windows dédiés aux paillasses | Pilotes USB propriétaires absents sous Linux. |

## 4. Sciences de l'ingénieur & STI2D

> **Avertissement** : domaine à stratégie mixte (Linux majoritaire, Windows/VDI pour salles spécialisées).

| Logiciel | Statut | Stratégie recommandée |
|---|:---:|---|
| SolidWorks / Inventor / CATIA | ❌ | Salle Windows conservée ou VDI GPU. FreeCAD/Onshape pour initiation. |
| KiCad | ✅ | Remplace Proteus/Multisim pour électronique. |
| FreeCAD / Blender | ✅ | Natifs. |
| Cura / PrusaSlicer | ✅ | Impression 3D native. |
| Automates (TIA Portal, Automgen) | ❌ | Postes Windows dédiés aux bancs d'essai. |

## Source

- Repo : [`lyux-desktop/docs/logiciels-compatibilite.md`](https://github.com/Luux-Manchot/lyux-desktop/blob/dev/docs/logiciels-compatibilite.md)
