# 57. Pod Domotique Carrefour d'Étage (ESP32-C6 + Radar LD2450 + Double ToF VL53L1X)

> **Catégorie :** Homelab & Domotique 19″ · **Fichiers STL :** 8 · **Supports :** `0 %` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Pod Domotique Carrefour d'Étage (ESP32-C6 + Radar LD2450 + Double ToF VL53L1X)" width="760"/>
</p>

## 📖 Article(s) associé(s)

- 📖 **[Radar mmWave HLK-LD2450 sous ESPHome](https://blog.ravindra-job.fr/iot/radar-mmwave-ld2450-esphome/)**

---

## 🎯 Présentation

Boîtier mural design multi-capteurs (radar mmWave HLK-LD2450 + double capteur de temps de vol optique + façade lisse ou PIR AM312) pour suivi de présence d'étage dans Home Assistant.

---

## 📦 Fichiers `.STL` (8 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. |
| :--- | :---: | :---: |
| [`01_CORPS_PRINCIPAL_POD.stl`](./stl/01_CORPS_PRINCIPAL_POD.stl) | `104.0 × 82.0 × 30.0 mm` | ~51.6 g |
| [`02A_FACADE_MINIMALISTE_LISSE.stl`](./stl/02A_FACADE_MINIMALISTE_LISSE.stl) | `104.0 × 82.0 × 11.2 mm` | ~19.5 g |
| [`02B_FACADE_AVEC_PIR_AM312.stl`](./stl/02B_FACADE_AVEC_PIR_AM312.stl) | `104.0 × 82.0 × 11.2 mm` | ~19.6 g |
| [`03_INSERT_OPTIQUE_LIDAR_GAUCHE.stl`](./stl/03_INSERT_OPTIQUE_LIDAR_GAUCHE.stl) | `24.4 × 53.7 × 18.0 mm` | ~5.9 g |
| [`04_DIFFUSEUR_LED_LECHE_MUR.stl`](./stl/04_DIFFUSEUR_LED_LECHE_MUR.stl) | `55.0 × 23.4 × 3.6 mm` | ~1.0 g |
| [`05_PLATINE_MURALE_INVISIBLE.stl`](./stl/05_PLATINE_MURALE_INVISIBLE.stl) | `66.0 × 48.0 × 7.3 mm` | ~8.7 g |
| [`06_LISERE_DECO_FACADE.stl`](./stl/06_LISERE_DECO_FACADE.stl) | `94.9 × 72.9 × 1.1 mm` | ~1.0 g |
| [`07_ADAPTATEUR_ESP32C6_SUPERMINI.stl`](./stl/07_ADAPTATEUR_ESP32C6_SUPERMINI.stl) | `52.0 × 25.6 × 6.5 mm` | ~2.2 g |

---

## ⚙️ Réglages Slicer recommandés (FDM · buse `0,4 mm`)

- **Matériau :** PETG ou PLA Mat Blanc
- **Hauteur de couche :** `0,20 mm` (`0,12–0,16 mm` pour figurines / filetages / tampons)
- **Générateur de parois :** **Arachne** · **1re couche :** largeur `0,40 mm`, compensation pied d'éléphant `0,18 mm`
- **Parois / Remplissage :** `3` périmètres · `15–20 %` Gyroïde
- **Supports :** **Aucun (`0 %`)** — toutes les pièces reposent à plat sur `Z = 0,000 mm`.

<p align="center"><a href="https://blog.ravindra-job.fr">blog.ravindra-job.fr</a> · <a href="../README.md">Catalogue complet</a></p>

<!-- 3MF_PACK_KOBRA_S1_START -->
## 🚀 Fichiers `.3mf` prêts à trancher — Anycubic Kobra S1 (3 matériaux usine · 0 Popup · 0 % Support)

> **Catalogue visuel interactif** : [`CATALOGUE.html`](./CATALOGUE.html) · **Matériau recommandé** : **PETG**

| Matériau | Profil Usine (0 Popup) | Fichier `.3mf` |
| :--- | :--- | :--- |
| 🟦 **PLA**  | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`57_KOBRA_S1_PLA.3mf`](./3mf/57_KOBRA_S1_PLA.3mf) (`133 Ko`) |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`57_KOBRA_S1_PETG.3mf`](./3mf/57_KOBRA_S1_PETG.3mf) (`132 Ko`) |
| ✨ **PLA Silk**  | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s` miroir) | [`57_KOBRA_S1_PLA_SILK.3mf`](./3mf/57_KOBRA_S1_PLA_SILK.3mf) (`132 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
