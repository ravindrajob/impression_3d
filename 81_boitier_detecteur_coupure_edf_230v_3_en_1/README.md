# 81. Boîtier 3-en-1 Détecteur Coupure EDF 230 V — V2 (Platine PCB 50×40 · Cloison Galvanique · ESP32-C3 / Aqara)

> **Catégorie :** Homelab & Domotique 19″ · **Fichiers STL :** 3 · **Supports :** `0 %` · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Boîtier 3-en-1 Détecteur Coupure EDF V2" width="760"/>
</p>

## 📖 Article associé

- **[Alerte coupure EDF à 3 € : 4 montages précis + reprise auto](https://blog.ravindra-job.fr/cloud/auto-healer-post-coupure-electrique-230v-docker-nfs-zigbee-aqara/)**

---

## Présentation (V2 — Platine PCB Primaire `50×40 mm`)

Boîtier `128 × 86 × 28 mm` à séparation galvanique physique `2,6 mm` (`GND_EDF ≠ GND_UPS`, zéro `230 V` nu dans le boîtier) :
- **Zone Gauche (`5V EDF PRIM`) :** platine **PCB standard FR4 `50 × 40 mm`** sur `4` plots `M2,5` (`44 × 34 mm`, `H = 4,5 mm`) regroupant le bornier `KF301` `5V EDF`, la résistance de décharge **`R_BL 1 kΩ` soudée en parallèle sur le PCB** (`< 100 ms`), et au choix le **Relais `5 V` `SRD-05VDC-SL-C`** (Sol. `1` & `3`) ou **`R1 330 Ω` + `Sharp PC817`** (Sol. `2`).
- **Zone Droite (`UPS / ZIGBEE`) :** berceau `ESP32-C3 SuperMini` (USB-C sur onduleur Eaton) + berceau `Aqara MCCGQ11LM` (`41,8 × 22,8 mm`, Sol. `3` congélateur), goulottes double mini-mur `IO4/GND` et `ILS`, `12` gravures intérieures vérifiées et QR Code `25 × 25 mm` au dos.

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Vues CAO Boîtier Détecteur EDF V2" width="760"/>
</p>

---

## Fichiers `.STL` (3 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. |
| :--- | :---: | :---: |
| [`00_PLATEAU_COMPLET_DETECTEUR_EDF_3EN1.stl`](./stl/00_PLATEAU_COMPLET_DETECTEUR_EDF_3EN1.stl) | `128.0 × 198.0 × 28.0 mm` | ~96.8 g |
| [`01_COQUE_BASSE_DETECTEUR_EDF_GALVANIQUE_GOULOTTES.stl`](./stl/01_COQUE_BASSE_DETECTEUR_EDF_GALVANIQUE_GOULOTTES.stl) | `128.0 × 104.0 × 28.0 mm` | ~65.9 g |
| [`02_COUVERCLE_VENTILE_DETECTEUR_EDF_3EN1.stl`](./stl/02_COUVERCLE_VENTILE_DETECTEUR_EDF_3EN1.stl) | `128.0 × 86.0 × 5.1 mm` | ~30.9 g |

---

## Réglages Slicer (FDM · buse `0,4 mm`)

- **Matériau :** PETG conseillé
- **Couche :** `0,20 mm` · **Parois :** `3` périmètres (**Arachne**), `20 %` Gyroïde
- **Supports :** aucun (`0 %`), pièces à plat sur `Z = 0,000 mm`.

<p align="center"><a href="https://blog.ravindra-job.fr">blog.ravindra-job.fr</a> · <a href="../README.md">Catalogue complet</a></p>

<!-- 3MF_PACK_KOBRA_S1_START -->
## Fichiers `.3mf` — Anycubic Kobra S1 (3 matériaux usine · 0 Popup · 0 % Support)

> **Catalogue visuel** : [`CATALOGUE.html`](./CATALOGUE.html) · **Matériau conseillé** : **PETG**

| Matériau | Profil Usine (0 Popup) | Fichier `.3mf` |
| :--- | :--- | :--- |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`81_KOBRA_S1_PETG.3mf`](./3mf/81_KOBRA_S1_PETG.3mf) (`199 Ko`) |
| 🟦 **PLA**  | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`81_KOBRA_S1_PLA.3mf`](./3mf/81_KOBRA_S1_PLA.3mf) (`199 Ko`) |
| ✨ **PLA Silk**  | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`81_KOBRA_S1_PLA_SILK.3mf`](./3mf/81_KOBRA_S1_PLA_SILK.3mf) (`199 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
