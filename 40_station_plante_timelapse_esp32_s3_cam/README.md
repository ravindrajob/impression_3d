# 40. Station Plante Timelapse Moderne V4 « Flora-Studio » (ESP32-S3 CAM)

> **Catégorie :** Jardin, Serre & Autonomie · **Fichiers STL :** 6 · **Supports :** `0 %` · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Station Plante Timelapse V4 Flora-Studio" width="760"/>
</p>

## 📖 Article associé

- **[Station plante timelapse photo ESP32-S3-CAM en 3D](https://blog.ravindra-job.fr/iot/station-plante-timelapse-photo-esp32-s3-cam-impression-3d/)**

---

## Présentation (V4 « Flora-Studio »)

Boîtier botanique minimaliste (`88 × 118 × 39 mm`, grands arrondis `R14 mm`, chanfrein `45°`, toit doux `8°`, imprimable bicolore sans AMS par pièces séparées) :
- **Façade moderne :** médaillon optique concentrique (`OV2640`, pare-soleil `45°`), diffuseur flash pilule `5000 K` clipsable (`40 × 12 mm`), grille `SHT41` à 7 fentes pilules verticales symétriques.
- **Socle lesté sculpté (`114 × 74 mm`, `R18`) :** bras arqués effilés (`0 %` porte-à-faux), 3 crans `0° / 15° / 30°`, molette 12 lobes `M4`, poche écrou trépied `1/4"-20` par le dessus et QR `20 × 20 mm` dessous.
- **Standard Électronique Pro :** double cloison thermique `2 + 4 + 2 mm`, sortie sondes `PG7` en zone haute (`Z = 43 mm`), berceaux moulés 4 côtés, **goulottes de câblage double mini-mur** (`LED→MOSFET`, `WAGO→ESP32`, `I2C`, `FPC`, `USB-C`), 11 gravures sans chevauchement et **QR Code `25 × 25 mm`** au dos.

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Vues CAO V4 Station Plante Timelapse" width="760"/>
</p>

---

## Fichiers `.STL` (6 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. |
| :--- | :---: | :---: |
| [`00_PLATEAU_COMPLET_STATION_PLANTE_KOBRA_S1.stl`](./stl/00_PLATEAU_COMPLET_STATION_PLANTE_KOBRA_S1.stl) | `184.0 × 198.9 × 91.2 mm` | ~229.4 g |
| [`01_CORPS_AVANT_STATION_PLANTE_CAM.stl`](./stl/01_CORPS_AVANT_STATION_PLANTE_CAM.stl) | `88.0 × 117.8 × 26.0 mm` | ~74.5 g |
| [`02_COUVERCLE_ARRIERE_ESP32_USBC.stl`](./stl/02_COUVERCLE_ARRIERE_ESP32_USBC.stl) | `88.0 × 114.3 × 14.8 mm` | ~42.3 g |
| [`03_DIFFUSEUR_LED_5000K_PLA_BLANC.stl`](./stl/03_DIFFUSEUR_LED_5000K_PLA_BLANC.stl) | `40.4 × 11.6 × 2.1 mm` | ~0.6 g |
| [`04_SOCLE_LESTE_BERCEAU_INCLINABLE_0_15_30.stl`](./stl/04_SOCLE_LESTE_BERCEAU_INCLINABLE_0_15_30.stl) | `114.0 × 74.0 × 91.2 mm` | ~108.8 g |
| [`05_MOLETTE_M4_ET_PASSE_FIL_SONDES_PG7.stl`](./stl/05_MOLETTE_M4_ET_PASSE_FIL_SONDES_PG7.stl) | `68.8 × 22.1 × 9.0 mm` | ~3.2 g |

---

## Réglages Slicer (FDM · buse `0,4 mm`)

- **Matériau :** PETG (conseillé) ou PLA+ mat
- **Couche :** `0,20 mm` · **Parois :** `3` périmètres (**Arachne**), `20 %` Gyroïde
- **1re couche :** `0,40 mm`, compensation pied d'éléphant `0,18 mm`
- **Supports :** aucun (`0 %`), pièces à plat sur `Z = 0,000 mm`.

<p align="center"><a href="https://blog.ravindra-job.fr">blog.ravindra-job.fr</a> · <a href="../README.md">Catalogue complet</a></p>

<!-- 3MF_PACK_KOBRA_S1_START -->
## Fichiers `.3mf` — Anycubic Kobra S1 (3 matériaux usine · 0 Popup · 0 % Support)

> **Catalogue visuel** : [`CATALOGUE.html`](./CATALOGUE.html) · **Matériau conseillé** : **PETG**

| Matériau | Profil Usine (0 Popup) | Fichier `.3mf` |
| :--- | :--- | :--- |
| 🟦 **PLA**  | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`40_KOBRA_S1_PLA.3mf`](./3mf/40_KOBRA_S1_PLA.3mf) (`234 Ko`) |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`40_KOBRA_S1_PETG.3mf`](./3mf/40_KOBRA_S1_PETG.3mf) (`234 Ko`) |
| ✨ **PLA Silk**  | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`40_KOBRA_S1_PLA_SILK.3mf`](./3mf/40_KOBRA_S1_PLA_SILK.3mf) (`234 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
