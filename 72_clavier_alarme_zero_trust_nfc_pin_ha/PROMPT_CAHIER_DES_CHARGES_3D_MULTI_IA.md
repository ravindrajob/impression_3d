# Cahier des Charges CAO 3D — Match Multi-IA : Boîtier Clavier d'Alarme Zero-Trust (`#72`)

> **Utilisation :** Copie-colle ce bloc tel quel à l'autre IA (et à nos agents CAO) pour comparer équitablement les 3 designs 3D sur les **mêmes cotes réelles exactes** !

```markdown
Tu es un ingénieur designer industriel expert en boîtiers électroniques FDM sans support.
Conçois le boîtier mural complet (OpenSCAD ou Python/CadQuery/manifold3d → STL binaires 100 % watertight, Z_min = 0,000 mm, **0 % support strict** sur Anycubic Kobra S1 250×250×250 mm, PETG noir mat ou PLA+ gris anthracite) d'un **Clavier d'Alarme Domotique Zero-Trust** d'entrée de maison (esthétique épurée type Ajax / Verisure / Apple Home).

### 1. Composants réels à loger (cotes EXACTES mesurées — tolérance jeu +0,40 mm)
1. **Clavier Matriciel PCB 4×4 (16 touches tactiles rigides)** : PCB `43,0 × 39,0 × 1,6 mm`, hauteur totale avec boutons `~9,5 mm`, connecteur header 8 broches en bas (`pas 2,54 mm`). Façade avant affleurante laissant dépasser proprement les 16 touches + cache visuel épuré.
2. **Lecteur RFID/NFC MFRC522 MINI (13,56 MHz)** : PCB `36,0 × 25,5 × 4,0 mm` — à placer **collé derrière une paroi frontale fine de `1,2 mm` maximum** (zéro métal devant !) avec un symbole d'ondes NFC gravé `0,6 mm` en face avant pour indiquer où poser le badge.
3. **Écran OLED 0,91" (128×32 I2C SSD1306)** : PCB `38,0 × 12,0 × 3,5 mm`, zone active visible `25,0 × 7,5 mm` — fenêtre biseautée à `45°` (0 % support) au-dessus du clavier.
4. **Barrette LED 8-bit WS2812B 5050** : PCB `53,5 × 10,0 × 3,0 mm` — placée en haut en bandeau de statut discret avec diffuseur mince (`0,6–0,8 mm` imprimable en blanc translucide ou fente indirecte).
5. **Touche secrète capacitive cachée TTP223** : PCB `15,0 × 11,0 × 2,0 mm` — logement interne plaqué contre le **flanc droit ou sous un motif discret de façade** (épaisseur plastique exactement **`1,6 mm`** pour détection fiable sans aucun trou visible !).
6. **Micro-switch Anti-Arrachement Mural (Tamper) `KW11-3Z`** : corps `19,8 × 10,2 × 6,4 mm`, levier ressort dépassant vers l'arrière — le levier doit être **comprimé automatiquement** par un ergot de la **platine murale arrière** quand le boîtier est verrouillé sur le mur, et se relâcher instantanément si on arrache ou soulève le boîtier !
7. **Cerveau `ESP32-S3 DevKitC-1 N16R8 (44 pins)`** : PCB `63,5 × 25,4 × 6,0 mm` (prévoir berceau + accès USB-C de maintenance par le bas ou l'intérieur).
8. **Module `UPS 18650 USB-C 5V 3A` (avec 1× ou 2× accu 18650)** : encombrement module double `99,0 × 43,0 × 23,0 mm` (ou variante compacte `1× 18650` `72 × 24 × 22 mm` + alim USB-C murale sortant par le bas/arrière avec canal serre-câble).
9. **Emplacement Évolutif Biométrie `Grow R503` (Option Vague 2)** : prévoir en façade (sous ou à côté de l'OLED) un **alésage circulaire `Ø 19,2 mm`** fermé par un **bouchon clipsable affleurant amovible** imprimé séparément → permet d'ajouter le vrai capteur d'empreinte `R503` plus tard sans réimprimer le boîtier !

### 2. Contraintes mécaniques & sécurité obligatoires
- **Architecture en 2 parties + platine murale anti-sabotage :**
  1. **Platine murale (`01_PLATINE_MURALE_TAMPER.stl`)** : vissée au mur par 2–4 vis fraisées (invisible une fois fermé) + ergot presseur du `KW11-3Z` + passage de câble dissimulé dans le mur ou goulotte basse.
  2. **Corps arrière électronique (`02_COQUE_ARRIERE_UPS_S3.stl`)** : se glisse sur la platine murale par crochets baïonnette vers le bas et se verrouille par **1 vis de sécurité cachée en dessous (`M3` + insert laiton `Ø 4,1 × 5,5 mm`)**. Contient `ESP32-S3`, `UPS 18650`, `KW11-3Z`, mini buzzer.
  3. **Façade inclinée ergonomique `15°` (`03_FACADE_CLAVIER_OLED_NFC.stl`)** : imprimée face avant sur `Z = 0` (`0 % support` !), reçoit `Clavier 4×4`, `OLED 0,91"`, `RC522` (zone `1,2 mm`), `WS2812`, `TTP223` caché (`1,6 mm`), et bouchon `Ø 19,2 mm` `R503`, fixée par 4 inserts `M3` internes (zéro vis visible en façade !).
- **Contraintes FDM strictes :** `0 % support`, tous surplombs `≤ 45°`, ponts `≤ 12 mm`, parois `≥ 2,4 mm` (sauf zones NFC `1,2 mm` et `TTP223` `1,6 mm`), zéro collision CSG entre toutes les pièces assemblées, encombrement global compact (`≤ 135 × 115 × 38 mm`).
- **Livrables attendus :** architecture mécanique justifiée, script CAO paramétrique complet, vérifications CSG de chaque composant interne, et planche de vues 3D (façade, intérieur ouvert, coupe latérale du mécanisme Tamper `KW11-3Z`).
```
