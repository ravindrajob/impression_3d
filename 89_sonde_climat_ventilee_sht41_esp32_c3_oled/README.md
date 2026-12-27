# 89. Sonde Climat Bi-Chambre Isolée Thermiquement (GY-SHT41 + ESP32-C3 OLED 0,42″ · Persiennes 45°)

> **Catégorie :** Homelab & Domotique 19″ · **Fichiers STL :** 3 · **Fichiers 3MF :** 3 · **Supports :** `0 %` · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Sonde Climat Bi-Chambre Isolée Thermiquement (GY-SHT41 + ESP32-C3 OLED 0,42″ · Persiennes 45°)" width="760"/>
</p>

## Présentation

Boîtier mural aimanté ou bureau à **double chambre thermique** : l'`ESP32-C3` est placé en partie haute (évacuation d'air chaud vers le haut) et séparé du capteur **`Sensirion GY-SHT41`** (`±0,2 °C`) par une double chicane à lame d'air de `3,6 mm`, évitant le biais d'auto-échauffement Wi-Fi.

## Spécifications (`0 % support` · `CSG = 0,000 mm³`)
- Dimensions : `54,0 × 82,0 × 22,4 mm` · `4×` inserts `M3` · `2×` aimants `10×3 mm`.
- Fenêtre biseautée `45°` centrée sur l'OLED `0,42"` (`GPIO5 SDA / GPIO6 SCL` partagés avec le `SHT41` à l'adresse I2C `0x44`).
- Goulotte centrale `4` fils I2C + persiennes `360°` autour de la chambre basse `SHT41`.
- **Matériau recommandé :** `PETG` ou `PLA` clair (blanc/gris conseillé si exposé près d'une fenêtre).

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Vues CAO 3D Projet #89" width="760"/>
</p>

---

## Fichiers `.STL` (3 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. |
| :--- | :---: | :---: |
| [`00_PLATEAU_COMPLET_SONDE_CLIMAT_SHT41.stl`](./stl/00_PLATEAU_COMPLET_SONDE_CLIMAT_SHT41.stl) | `116.0 × 82.0 × 20.0 mm` | ~34 g |
| [`01_BASE_BICHAMBRE_SHT41_ESP32C3_GOULOTTE.stl`](./stl/01_BASE_BICHAMBRE_SHT41_ESP32C3_GOULOTTE.stl) | `54.0 × 82.0 × 20.0 mm` | ~25 g |
| [`02_COUVERCLE_FENETRE_OLED042_GRILLE_SHT41.stl`](./stl/02_COUVERCLE_FENETRE_OLED042_GRILLE_SHT41.stl) | `54.0 × 82.0 × 6.0 mm` | ~9 g |

---

## Fichiers `.3mf` — Anycubic Kobra S1 (3 matériaux usine · 0 Popup · 0 % Support)

> **Catalogue visuel** : [`CATALOGUE.html`](./CATALOGUE.html) · **Matériau conseillé** : **PETG**

| Matériau | Profil Usine (0 Popup) | Fichier `.3mf` |
| :--- | :--- | :--- |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`89_KOBRA_S1_PETG.3mf`](./3mf/89_KOBRA_S1_PETG.3mf) (`111 Ko`) |
| 🟦 **PLA** | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`89_KOBRA_S1_PLA.3mf`](./3mf/89_KOBRA_S1_PLA.3mf) (`111 Ko`) |
| ✨ **PLA Silk** | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`89_KOBRA_S1_PLA_SILK.3mf`](./3mf/89_KOBRA_S1_PLA_SILK.3mf) (`111 Ko`) |

<p align="center"><a href="https://blog.ravindra-job.fr">blog.ravindra-job.fr</a> · <a href="../README.md">Catalogue complet</a></p>
