# 80. Boîtier Contrôleur WLED Pro (ESP32 + SN74AHCT125N + R1 330 Ω + C1 1000 µF + Fuse 10 A)

> **Catégorie :** Homelab & Domotique · **Fichiers STL :** 3 · **Supports :** `0 %` · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Boîtier Contrôleur WLED Pro ouvert avec ESP32, SN74AHCT125N DIP-14, Wago et rubans LED" width="760"/>
</p>

## 📖 Article associé

- **[WLED sur ESP32 : WS2812B et SK6812 RGBW](https://blog.ravindra-job.fr/iot/wled-rubans-led-esp32-home-assistant/)**

---

## Présentation

Boîtier ventilé (`152 × 104 × 30 mm`, 4 pattes `M4` arrière TV/meuble) organisant la chaîne WLED sur **2 rangées séparées sans aucun fil croisé** :
- **Rangée logique :** **`ESP32 DevKit USB-C`** (`56 × 29 mm`, port `USB-C` accessible flanc gauche) → goulotte `IO16` → **`SN74AHCT125N` DIP-14** (`3,3 V → 5 V`, entrées inutilisées au `GND`) → **`R1 330 Ω`** en série sur `DATA` → sortie `LED OUT`.
- **Rangée puissance `5 V` :** entrée `5V IN` → **porte-fusible lame `10 A`** → **`Wago 221-413 (+5V)`** ↔ **`C1 1000 µF / 16 V`** (strictement **en parallèle**) ↔ **`Wago 221-413 (GND)`** → double sortie (`LED OUT` + injection `5 m`).
- **Finition :** `16` gravures intérieures `0,000000 mm³` chevauchement, goulottes double mini-mur, couvercle ventilé gravé `WLED · ESP32 + 74AHCT125N` (`4× M3` `45°`, `0,00 mm²` surplomb) et **QR Code `25 × 25 mm`** au dos.

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Plan intérieur, vues 3D, couvercle ventilé et QR Code Boîtier WLED" width="760"/>
</p>

---

## Fichiers `.STL` (3 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. (PETG) |
| :--- | :---: | :---: |
| [`00_PLATEAU_COMPLET_BOITIER_WLED_ESP32.stl`](./stl/00_PLATEAU_COMPLET_BOITIER_WLED_ESP32.stl) | `152.0 × 234.0 × 27.0 mm` | ~124.6 g |
| [`01_COQUE_BASSE_WLED_ESP32_74AHCT125N_GOULOTTES.stl`](./stl/01_COQUE_BASSE_WLED_ESP32_74AHCT125N_GOULOTTES.stl) | `152.0 × 123.0 × 27.0 mm` | ~80.6 g |
| [`02_COUVERCLE_VENTILE_WLED_ESP32_74AHCT125N.stl`](./stl/02_COUVERCLE_VENTILE_WLED_ESP32_74AHCT125N.stl) | `152.0 × 104.0 × 5.1 mm` | ~44.0 g |

---

## Réglages Slicer (FDM · buse `0,4 mm`)

- **Matériau :** **PETG** (conseillé) ou PLA+
- **Couche :** `0,20 mm` · **Parois :** `3` périmètres (**Arachne**), `20 %` Gyroïde
- **1re couche :** `0,40 mm`, compensation pied d'éléphant `0,18 mm`
- **Supports :** aucun (`0 %`), pièces à plat sur `Z = 0,000 mm`.

<p align="center"><a href="https://blog.ravindra-job.fr">blog.ravindra-job.fr</a> · <a href="../README.md">Catalogue complet</a></p>

<!-- 3MF_PACK_KOBRA_S1_START -->
## Fichiers `.3mf` — Anycubic Kobra S1 (3 matériaux usine · 0 Popup · 0 % Support)

> **Catalogue visuel** : [`CATALOGUE.html`](./CATALOGUE.html) · **Matériau conseillé** : **PETG**

| Matériau | Profil Usine (0 Popup) | Fichier `.3mf` |
| :--- | :--- | :--- |
| 🟦 **PLA**  | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`80_KOBRA_S1_PLA.3mf`](./3mf/80_KOBRA_S1_PLA.3mf) (`202 Ko`) |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`80_KOBRA_S1_PETG.3mf`](./3mf/80_KOBRA_S1_PETG.3mf) (`201 Ko`) |
| ✨ **PLA Silk**  | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`80_KOBRA_S1_PLA_SILK.3mf`](./3mf/80_KOBRA_S1_PLA_SILK.3mf) (`201 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
