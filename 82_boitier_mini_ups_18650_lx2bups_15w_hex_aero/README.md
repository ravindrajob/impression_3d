# 82. Boîtier Mini-UPS 18650 Ventilé « Hex-Aero Vitrine » V2 (LX-2BUPS 15 W · Double Sortie USB-C)

> **Catégorie :** Homelab & Domotique 19″ · **Fichiers STL :** 3 · **Supports :** `0 %` · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Boîtier Mini-UPS 18650 Hex-Aero V2 Ouvert" width="760"/>
</p>

## 📖 Article associé

- **[LX-2BUPS : un mini-UPS 18650 pour ESP32 et Raspberry Pi](https://blog.ravindra-job.fr/iot/mini-ups-18650-type-c-15w-onduleur-diy/)**

---

## Présentation (V2 — `USB-C IN` + `2× USB-C OUT` + `2× 18650` côte à côte)

Boîtier rack/mur ventilé `126 × 64 × 34 mm` pour le module `LX-2BUPS` (`89 × 41 × 22 mm`, `2× 18650` `1S2P` côte à côte sous le PCB) :
- **Ventilation convective totale :** `30` alvéoles `Hex-Aero 47°` (`0,00 mm²` de surplomb), cheminée inférieure et cadre supérieur « Vitrine PCB ».
- **Entrée `USB-C IN` (`-X`) + Double sortie `USB-C 1 / USB-C 2` (`+X`) :** baie de sortie droite avec berceau **`C_OUT 470 µF / 16 V`** Low-ESR et `2` goulottes `18 AWG` (Raspberry Pi + ESP32).
- **4 plots en D (`81 × 33 mm`)** dégageant le porte-piles `18650`, gravures anti-inversion `+ / -` et QR Code `25 × 25 mm` au dos.

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Vues CAO Boîtier Mini-UPS 18650 V2" width="760"/>
</p>

---

## Fichiers `.STL` (3 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. |
| :--- | :---: | :---: |
| [`00_PLATEAU_COMPLET_MINI_UPS_18650_HEX_AERO.stl`](./stl/00_PLATEAU_COMPLET_MINI_UPS_18650_HEX_AERO.stl) | `149.0 × 136.0 × 34.0 mm` | ~70.4 g |
| [`01_COQUE_VENTILEE_HEX_AERO_LX2BUPS_18650.stl`](./stl/01_COQUE_VENTILEE_HEX_AERO_LX2BUPS_18650.stl) | `149.0 × 64.0 × 34.0 mm` | ~55.3 g |
| [`02_CADRE_VITRINE_PCB_MINI_UPS_LX2BUPS.stl`](./stl/02_CADRE_VITRINE_PCB_MINI_UPS_LX2BUPS.stl) | `126.0 × 64.0 × 5.3 mm` | ~15.1 g |

---

## Réglages Slicer (FDM · buse `0,4 mm`)

- **Matériau obligatoire :** **PETG** ou **ASA** (chauffe `SS54 / 2R2` ~`65 °C` — ne pas utiliser de PLA)
- **Couche :** `0,20 mm` · **Parois :** `3` périmètres (**Arachne**), `20 %` Gyroïde
- **Supports :** aucun (`0 %`), pièces à plat sur `Z = 0,000 mm`.

<p align="center"><a href="https://blog.ravindra-job.fr">blog.ravindra-job.fr</a> · <a href="../README.md">Catalogue complet</a></p>

<!-- 3MF_PACK_KOBRA_S1_START -->
## Fichiers `.3mf` — Anycubic Kobra S1 (3 matériaux usine · 0 Popup · 0 % Support)

> **Catalogue visuel** : [`CATALOGUE.html`](./CATALOGUE.html) · **Matériau conseillé** : **PETG**

| Matériau | Profil Usine (0 Popup) | Fichier `.3mf` |
| :--- | :--- | :--- |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`82_KOBRA_S1_PETG.3mf`](./3mf/82_KOBRA_S1_PETG.3mf) (`164 Ko`) |
| 🟦 **PLA** *(gabarit)* | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`82_KOBRA_S1_PLA.3mf`](./3mf/82_KOBRA_S1_PLA.3mf) (`164 Ko`) |
| ✨ **PLA Silk** *(gabarit)* | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`82_KOBRA_S1_PLA_SILK.3mf`](./3mf/82_KOBRA_S1_PLA_SILK.3mf) (`164 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
