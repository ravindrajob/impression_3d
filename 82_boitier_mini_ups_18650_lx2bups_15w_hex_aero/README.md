# 82. Boîtier Mini-UPS 18650 Ventilé « Hex-Aero Vitrine » (LX-2BUPS 15 W)

> **Catégorie :** Homelab & Domotique · **Fichiers STL :** 3 · **Supports :** `0 %` (`3,08 mm²` surplomb!) · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Boîtier Mini-UPS 18650 Hex-Aero Vitrine sur étagère rack 1U" width="760"/>
</p>

## 📖 Article associé

- **[LX-2BUPS : un mini-UPS 18650 pour ESP32 et Raspberry Pi](https://blog.ravindra-job.fr/iot/mini-ups-18650-type-c-15w-onduleur-diy/)**

---

## Présentation

Boîtier rack/mur ultra-aéré (`126 × 64 × 37 mm`, pattes `M4` `149 mm`) calibré sur les cotes exactes du **`LX-2BUPS`** (`89 × 41 × 22 mm`, entraxes `81 × 33 mm`) :
- **Ventilation convective « Hex-Aero 47° » :** `30` alvéoles hexagonales pointues `47°` sur les 2 flancs longs (zéro support, vue directe sur les `2× 18650` + refroidissement `SS54` / `2R2` / `TC4056A`), entrées cheminée au fond et **cadre-fenêtre ouvert « Vitrine PCB »** chanfreiné `45°` (`83 × 37 mm`).
- **Baie de sortie filtrée :** berceau condensateur **`C_OUT 470 µF / 16 V` Low-ESR** + **goulottes double mini-mur** `18 AWG` vers **Jack `DC 5,5×2,1 mm`** et 2e sortie `5 V` (`ESP32` + `Raspberry Pi`).
- **Sécurité & finition :** `4×` plots PCB en D (`0` collision avec le double porte-18650), gravures de polarité **`+ USB-C | 18650 -`** au fond et sur le cadre, `4×` inserts laiton `M3` et **QR Code `25 × 25 mm`** au dos.

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Plan intérieur, 30 alvéoles Hex-Aero 47°, cadre Vitrine PCB et QR Code" width="760"/>
</p>

---

## Fichiers `.STL` (3 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. (PETG) |
| :--- | :---: | :---: |
| [`00_PLATEAU_COMPLET_MINI_UPS_18650_HEX_AERO.stl`](./stl/00_PLATEAU_COMPLET_MINI_UPS_18650_HEX_AERO.stl) | `149.0 × 136.0 × 34.0 mm` | ~70.5 g |
| [`01_COQUE_VENTILEE_HEX_AERO_LX2BUPS_18650.stl`](./stl/01_COQUE_VENTILEE_HEX_AERO_LX2BUPS_18650.stl) | `149.0 × 64.0 × 34.0 mm` | ~55.4 g |
| [`02_CADRE_VITRINE_PCB_MINI_UPS_LX2BUPS.stl`](./stl/02_CADRE_VITRINE_PCB_MINI_UPS_LX2BUPS.stl) | `126.0 × 64.0 × 5.3 mm` | ~15.1 g |

---

## Réglages Slicer (FDM · buse `0,4 mm`)

- **Matériau :** **PETG** ou **ASA** obligatoire (dissipation `60–75 °C` > `8 W`, éviter le PLA)
- **Couche :** `0,20 mm` · **Parois :** `3–4` périmètres (**Arachne**), `25 %` Gyroïde
- **1re couche :** `0,40 mm`, compensation pied d'éléphant `0,18 mm`
- **Supports :** aucun (`0 %`), pièces à plat sur `Z = 0,000 mm`.

<p align="center"><a href="https://blog.ravindra-job.fr">blog.ravindra-job.fr</a> · <a href="../README.md">Catalogue complet</a></p>

<!-- 3MF_PACK_KOBRA_S1_START -->
## Fichiers `.3mf` — Anycubic Kobra S1 (3 matériaux usine · 0 Popup · 0 % Support)

> **Catalogue visuel** : [`CATALOGUE.html`](./CATALOGUE.html) · **Matériau conseillé** : **PETG**

| Matériau | Profil Usine (0 Popup) | Fichier `.3mf` |
| :--- | :--- | :--- |
| 🟦 **PLA**  | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`82_KOBRA_S1_PLA.3mf`](./3mf/82_KOBRA_S1_PLA.3mf) (`165 Ko`) |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`82_KOBRA_S1_PETG.3mf`](./3mf/82_KOBRA_S1_PETG.3mf) (`165 Ko`) |
| ✨ **PLA Silk**  | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`82_KOBRA_S1_PLA_SILK.3mf`](./3mf/82_KOBRA_S1_PLA_SILK.3mf) (`165 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
