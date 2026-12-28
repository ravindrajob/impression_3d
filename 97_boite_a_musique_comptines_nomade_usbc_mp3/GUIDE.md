# Guide Complet de Fabrication & Câblage — Projet #97 (Boîte à Musique Nomade USB-C MP3)

## 1. Liste des composants (`~9 €` au total sur AliExpress)
| Composant | Référence / Cotes exactes | Rôle |
| :--- | :--- | :--- |
| **Module MP3 + Ampli 5 W + 8 Mo USB** | **`DY-SV8F`** (`35 × 35 mm`, DIP `CON1=0, CON2=1, CON3=0`) | Lit les MP3 directement sur `IO0..IO5` sans Arduino + monte en clé USB `8 Mo` |
| **Haut-parleur** | **Rond `Ø 40 mm` · `4 Ω 3 W`** (aimant néodyme plat `5–6 mm`) | Son clair et doux dans la chambre acoustique |
| **Batterie** | **LiPo `103450` `3,7 V 2000 mAh`** (`50 × 34 × 10 mm`) | `~18–25 h` d'autonomie en transport |
| **Chargeur LiPo** | **`TP4056` avec protection `DW01A`** (`26 × 17 mm`) | Charge USB `5 V` + protection court-circuit & décharge |
| **Unique Port USB-C** | **Embase USB-C 2.0 femelle** (`VBUS, GND, D+, D-`, résistances `5,1 kΩ` sur `CC1/CC2`) | 1 seul port externe pour charger la LiPo ET copier les MP3 sur PC/Mac |
| **Interrupteur** | **`KCD11` (`13,9 × 10,4 mm`)** | Coupe 100 % la batterie dans le sac à langer |
| **Boutons & Visserie** | **`6×` micro-switchs `6 × 6 × 5 mm`** + `4×` inserts `M3` + `4×` vis CHC `M3×10` + `2× M3×6` (platine) + `1×` diode Schottky `1N5819` | Montage scellé zéro vis en façade |

## 2. Configuration & Câblage (0 ligne de code !)
1. **Réglage DIP `DY-SV8F` :** positionner les 3 micro-switchs sur **`0 – 1 – 0`** (*I/O Independent Mode 1* : 1 appui = joue la piste en entier et interrompt la précédente).
2. **Alimentation & Unique Port USB-C :**
   - *Astuce pratique :* la prise USB-C d'un `TP4056` standard ne câble que l'alimentation (pas `D+/D-`). Pour tout faire sur **1 seul port USB-C externe**, placer la mini embase USB-C 2.0 femelle sur la fenêtre latérale :
     - `USB-C VBUS` → `TP4056 IN+` **ET** (via anode→cathode diode Schottky `1N5819`) → `DY-SV8F 5V_USB`
     - `USB-C GND` → `TP4056 IN−` et `GND` commun `DY-SV8F`
     - `USB-C D+ / D-` → broches data `D+ / D-` du port Micro-USB de la `DY-SV8F` (ou liaison sans micro-soudure via un mini-pigtail Micro-USB mâle branché sur la `DY-SV8F`)
   - *Variante ultra-simple (0 soudure data) :* si tu ne changes les comptines qu'une fois de temps en temps, expose directement la prise USB-C du `TP4056` pour la charge et copie les MP3 via le port Micro-USB interne de la `DY-SV8F` avant de refermer les `4` vis `M3`.
   - `LiPo B+ / B−` → `TP4056 B+ / B−`
   - `TP4056 OUT+` → `KCD11` → `DY-SV8F VCC (3,7–5 V)` ; `TP4056 OUT−` → `DY-SV8F GND`
3. **Haut-parleur & 6 Boutons :**
   - `DY-SV8F SPK+ / SPK−` → Haut-parleur `Ø 40 mm 4 Ω 3 W`
   - Une patte de chaque micro-switch `6 × 6 mm` au `GND` commun, l'autre patte sur :
     - `IO0` (Escargot `00001.mp3`) · `IO1` (Bateau `00002.mp3`) · `IO2` (Ani Couni `00003.mp3`) · `IO3` (Tape Mains `00004.mp3`) · `IO4` (Afrique `00005.mp3`) · `IO5` (STOP `00006.mp3`)

## 3. Copie des 6 MP3 & Réglage Parental du Volume
1. Mettre l'interrupteur `KCD11` sur **OFF** et brancher le câble USB-C sur ton ordinateur : un disque USB de `8 Mo` apparaît.
2. Copier les 6 fichiers du dossier `A_COPIER_SUR_USB_DYSV8F/` (`00001.mp3` à `00006.mp3`, `2,77 Mo` utilisés sur `8 Mo`) à la racine du disque USB. Les 5 pistes fournies sont des arrangements instrumentaux/percussions libres de droits prêts à l'emploi ; tu peux remplacer n'importe quelle piste (ex. version chantée personnelle ou *Marie Toupie*) en renommant ton propre MP3 `00001.mp3`..`00005.mp3`.
3. Éjecter, allumer `KCD11`, appuyer sur un bouton et régler le **petit potentiomètre bleu** de la `DY-SV8F` au volume maximal doux pour bébé, puis visser les `4` vis CHC `M3 × 10 mm` au dos.
