# 79. Boîtier 3D Extérieur Portail CAME Zigbee / Thread (ESP32-C6 · 24 V~ · 2-7 · ILS)

> **Catégorie :** Homelab & Domotique · **Fichiers STL :** 3 · **Supports :** `0 %` · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Boîtier 3D Portail CAME Zigbee/Thread ouvert avec goulottes de fils" width="760"/>
</p>

## 📖 Article associé

- **[Domotiser son portail CAME en Thread/Zigbee](https://blog.ravindra-job.fr/iot/domotiser-portail-came-zigbee-thread-diy/)**

---

## Présentation

Boîtier extérieur à feuillure anti-ruissellement (`136 × 112 × 32 mm`, pattes murales `M4` affleurantes `158 mm`) calibré pour la BOM complète de l'article (`ZR24N`, `ZBX7N`, `BX-74/78`, `ZA3P`, `ZF1N`, `ZL92`) :
- **Berceaux moulés sur mesure** (mini-murs + plots anti-soudures `1,4 mm`) : **Pont + Buck `24 V AC → 5 V DC`** (`27 × 52 mm`), **`ESP32-C6 / H2 SuperMini`** (`18,6 × 23,2 mm`, `USB-C` + antenne dégagés), **`R1 10 kΩ`** pull-up, **`2× Wago 221-412`** et **Relais `5 V` 1CH optocouplé** (`27 × 52 mm`).
- **Goulottes de câblage intégrées (double mini-mur)** traçant chaque faisceau sans aucun croisement : `10-11 24V~` → `Buck`, rail haut `+5V / GND` → `ESP32-C6` & `Relais`, canal signal `IO4 >IN`, corridor central `ILS IP67` entre les `2× Wago` → `R1 10 kΩ` → `GPIO5`, et `2-7 SEC` → `COM / NO`.
- **21 gravures intérieures** vérifiées `0,000000 mm³` chevauchement, repères PG7 alignés sur le couvercle (`4×` vis inox `M3` fraisées `45°` dans `4×` inserts laiton `M3`), **`3×` alésages `PG7` sans support** et **QR Code `25 × 25 mm`** gravé au dos.

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Plan intérieur, vues 3D, couvercle et QR Code Boîtier Portail CAME" width="760"/>
</p>

---

## Fichiers `.STL` (3 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. (PETG) |
| :--- | :---: | :---: |
| [`00_PLATEAU_COMPLET_BOITIER_PORTAIL_CAME.stl`](./stl/00_PLATEAU_COMPLET_BOITIER_PORTAIL_CAME.stl) | `158.0 × 232.0 × 29.0 mm` | ~125.1 g |
| [`01_COQUE_BASSE_BOITIER_PORTAIL_CAME_GOULOTTES.stl`](./stl/01_COQUE_BASSE_BOITIER_PORTAIL_CAME_GOULOTTES.stl) | `158.0 × 112.0 × 29.0 mm` | ~82.1 g |
| [`02_COUVERCLE_ETANCHE_BOITIER_PORTAIL_CAME.stl`](./stl/02_COUVERCLE_ETANCHE_BOITIER_PORTAIL_CAME.stl) | `136.0 × 112.0 × 5.3 mm` | ~43.1 g |

---

## Réglages Slicer (FDM · buse `0,4 mm`)

- **Matériau :** **PETG** (conseillé) ou **ASA** (plein soleil)
- **Couche :** `0,20 mm` · **Parois :** `3` périmètres (**Arachne**), `20 %` Gyroïde
- **1re couche :** `0,40 mm`, compensation pied d'éléphant `0,18 mm`
- **Supports :** aucun (`0 %`), pièces à plat sur `Z = 0,000 mm`.

<p align="center"><a href="https://blog.ravindra-job.fr">blog.ravindra-job.fr</a> · <a href="../README.md">Catalogue complet</a></p>

<!-- 3MF_PACK_KOBRA_S1_START -->
## Fichiers `.3mf` — Anycubic Kobra S1 (3 matériaux usine · 0 Popup · 0 % Support)

> **Catalogue visuel** : [`CATALOGUE.html`](./CATALOGUE.html) · **Matériau conseillé** : **PETG**

| Matériau | Profil Usine (0 Popup) | Fichier `.3mf` |
| :--- | :--- | :--- |
| 🟦 **PLA**  | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`79_KOBRA_S1_PLA.3mf`](./3mf/79_KOBRA_S1_PLA.3mf) (`207 Ko`) |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`79_KOBRA_S1_PETG.3mf`](./3mf/79_KOBRA_S1_PETG.3mf) (`207 Ko`) |
| ✨ **PLA Silk**  | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`79_KOBRA_S1_PLA_SILK.3mf`](./3mf/79_KOBRA_S1_PLA_SILK.3mf) (`207 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
