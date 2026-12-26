# 80. Boîtier Contrôleur WLED Pro V2 (Platine PCB 70×50 · ESP32 · SN74AHCT125N · 2× Fusibles 10 A)

> **Catégorie :** Domotique & Électronique · **Fichiers STL :** 3 · **Supports :** `0 %` · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Boîtier Contrôleur WLED Pro V2 PCB 70x50" width="760"/>
</p>

## 📖 Article associé

- **[WLED sur ESP32 : WS2812B et SK6812 RGBW](https://blog.ravindra-job.fr/iot/wled-rubans-led-esp32-home-assistant/)**

---

## Présentation (V2 — Platine PCB `70×50 mm` + Bus `20 A` séparé)

Boîtier `168 × 108 × 32 mm` conçu sur le schéma IEC exact de l'article (`Mean Well LRS-100-5` `5 V / 20 A`) :
- **Platine PCB standard FR4 `70 × 50 mm`** montée sur `4` plots `M2,5` (`64 × 44 mm`, `H = 5 mm` pour les soudures) regroupant toute l'électronique soudée : `ESP32 DevKit USB-C`, `SN74AHCT125N` DIP-14 sur support (`+ 100 nF`, `1OE & 2OE..4A → GND`), `R1 330 Ω` et `C1 1000 µF / 16 V` (en parallèle sur `+5 V / GND`).
- **Bus de puissance `20 A` hors PCB :** `2×` `Wago 221-415` (`+5 V` et `GND` commun) + `2×` porte-fusibles lame `10 A` en série uniquement sur les départs `+5 V` (`LED 1` + double injection `INJ 2` pour rubans `5 m`).
- **9 goulottes double mini-mur** séparant `+5 V`, `GND`, alimentation PCB et `DATA 5 V` (canal supérieur dédié), `14` gravures intérieures vérifiées (`0,000000 mm³`), couvercle ventilé `4× M3` et QR Code `25 × 25 mm` au dos.

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Vues CAO Boîtier WLED V2" width="760"/>
</p>

---

## Fichiers `.STL` (3 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. |
| :--- | :---: | :---: |
| [`00_PLATEAU_COMPLET_BOITIER_WLED_ESP32.stl`](./stl/00_PLATEAU_COMPLET_BOITIER_WLED_ESP32.stl) | `168.0 × 240.0 × 32.0 mm` | ~146.6 g |
| [`01_BASE_BOITIER_WLED_ESP32_74AHCT125N.stl`](./stl/01_BASE_BOITIER_WLED_ESP32_74AHCT125N.stl) | `168.0 × 124.0 × 32.0 mm` | ~96.7 g |
| [`01_COQUE_BASSE_WLED_ESP32_74AHCT125N_GOULOTTES.stl`](./stl/01_COQUE_BASSE_WLED_ESP32_74AHCT125N_GOULOTTES.stl) | `152.0 × 123.0 × 27.0 mm` | ~80.6 g |
| [`02_COUVERCLE_VENTILE_BOITIER_WLED_ESP32.stl`](./stl/02_COUVERCLE_VENTILE_BOITIER_WLED_ESP32.stl) | `168.0 × 108.0 × 5.1 mm` | ~49.8 g |
| [`02_COUVERCLE_VENTILE_WLED_ESP32_74AHCT125N.stl`](./stl/02_COUVERCLE_VENTILE_WLED_ESP32_74AHCT125N.stl) | `152.0 × 104.0 × 5.1 mm` | ~44.0 g |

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
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`80_KOBRA_S1_PETG.3mf`](./3mf/80_KOBRA_S1_PETG.3mf) (`241 Ko`) |
| 🟦 **PLA**  | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`80_KOBRA_S1_PLA.3mf`](./3mf/80_KOBRA_S1_PLA.3mf) (`241 Ko`) |
| ✨ **PLA Silk**  | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`80_KOBRA_S1_PLA_SILK.3mf`](./3mf/80_KOBRA_S1_PLA_SILK.3mf) (`241 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
