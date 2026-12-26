# 81. Boîtier 3-en-1 Détecteur Coupure EDF 230 V (Auto-Healer Homelab)

> **Catégorie :** Homelab & Domotique · **Fichiers STL :** 3 · **Supports :** `0 %` · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Boîtier 3-en-1 Détecteur Coupure EDF 230 V ouvert avec cloison galvanique" width="760"/>
</p>

## 📖 Article associé

- **[Alerte coupure EDF à 3 € : 4 montages précis + reprise auto](https://blog.ravindra-job.fr/cloud/auto-healer-post-coupure-electrique-230v-docker-nfs-zigbee-aqara/)**

---

## Présentation

Boîtier compact à **cloison galvanique centrale** (`128 × 86 × 31 mm`, `4×` pattes `M4`) compatible avec les **3 montages DIY** de l'article (`5 V DC` TBTS issu d'un chargeur mural CE, zéro `230 V` nu) :
- **Zone gauche (`5V EDF PRIM`) :** goulotte `R_BL 1 kΩ` (décharge `< 100 ms`) + berceau universel `51 × 27 mm` pour **Relais `5 V` (`SRD-05VDC-SL-C`)** ou **Optocoupleur `Sharp PC817` + `R1 330 Ω`**.
- **Cloison galvanique centrale (`2,6 mm`) :** matérialise **`GND_EDF ≠ GND_UPS`** avec un unique passage 2 fils secs.
- **Zone droite (`UPS / ZIGBEE`) :** jonction en T double mini-mur vers **`ESP32-C3 SuperMini`** (`IO4/GND`, `USB-C` flanc droit vers onduleur Eaton) **ou** baie dédiée **`Aqara MCCGQ11LM`** (`41,8 × 22,8 mm`, Solution 3 congélateur/garage).
- **Finition :** `12` gravures intérieures `0,000000 mm³` chevauchement, couvercle ventilé (`4× M3` `45°`, `0,00 mm²` surplomb) et **QR Code `25 × 25 mm`** au dos.

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Plan intérieur, cloison galvanique, couvercle et QR Code Boîtier EDF #81" width="760"/>
</p>

---

## Fichiers `.STL` (3 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. (PETG) |
| :--- | :---: | :---: |
| [`00_PLATEAU_COMPLET_DETECTEUR_EDF_3EN1.stl`](./stl/00_PLATEAU_COMPLET_DETECTEUR_EDF_3EN1.stl) | `128.0 × 198.0 × 28.0 mm` | ~96.6 g |
| [`01_COQUE_BASSE_DETECTEUR_EDF_GALVANIQUE_GOULOTTES.stl`](./stl/01_COQUE_BASSE_DETECTEUR_EDF_GALVANIQUE_GOULOTTES.stl) | `128.0 × 104.0 × 28.0 mm` | ~65.8 g |
| [`02_COUVERCLE_VENTILE_DETECTEUR_EDF_3EN1.stl`](./stl/02_COUVERCLE_VENTILE_DETECTEUR_EDF_3EN1.stl) | `128.0 × 86.0 × 5.1 mm` | ~30.9 g |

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
| 🟦 **PLA**  | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`81_KOBRA_S1_PLA.3mf`](./3mf/81_KOBRA_S1_PLA.3mf) (`190 Ko`) |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`81_KOBRA_S1_PETG.3mf`](./3mf/81_KOBRA_S1_PETG.3mf) (`190 Ko`) |
| ✨ **PLA Silk**  | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`81_KOBRA_S1_PLA_SILK.3mf`](./3mf/81_KOBRA_S1_PLA_SILK.3mf) (`190 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
