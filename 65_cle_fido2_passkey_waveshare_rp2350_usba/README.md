# 65. Boîtier EDC Clé FIDO2 / Passkey (Waveshare RP2350-USB-A · pico-fido)

> **Catégorie :** EDC & Cybersécurité · **Fichiers STL :** 3 · **Supports :** `0 %` · **CSG :** `0,000000 mm³` · **[⬅️ Retour au catalogue](../README.md)**

<p align="center">
  <img src="./images/preview_01.jpg" alt="Boîtier V2 Waveshare RP2350-USB-A" width="760"/>
</p>

## 📖 Article associé

- **[Passkey FIDO2 : YubiKey vs clé DIY RP2350](https://blog.ravindra-job.fr/cloud/passkey-fido2-yubikey-vs-rp2350-diy/)**

---

## Présentation (V2)

Boîtier compact (`49,0 × 28,0 × 14,0 mm`) calibré sur les cotes officielles de la **`Waveshare RP2350-USB-A`** (`33,0 × 17,5 mm`) :
- **Connectique exacte :** USB-C femelle (`-X`, fenêtre chanfreinée `10,4 × 5,2 mm`) et USB-A femelle PIO-USB (`+X`, créneau `14,8 mm` fermé par le capot, zéro pont).
- **Façade sobre sans vis :** touche tactile flexible `BOOT` (validation de présence FIDO2), accès affleurant `RESET` (`Ø 2,2 mm`) et hublot LED `WS2812` (`Ø 3,0 mm`).
- **Assemblage :** 2 vis `M2×8` fraisées par le dessous dans 2 inserts laiton `M2` (`Ø 3,1 × 4,0 mm`), feuillure périphérique, stries de grip, chanfreins `45°`, œillet porte-clés renforcé et QR `12×12 mm` dessous.
- **Plateau `00` :** imprime directement une paire (clé quotidienne + clé de secours, `~18 g`).

## Vues CAO 3D

<p align="center">
  <img src="./images/preview_02.jpg" alt="Vues CAO 4 panneaux Boîtier V2 RP2350-USB-A" width="760"/>
</p>

---

## Fichiers `.STL` (3 pièces)

| Fichier `.STL` | Dimensions (`X × Y × Z`) | Masse est. |
| :--- | :---: | :---: |
| [`00_PLATEAU_PAIRE_CLES_FIDO2_RP2350.stl`](./stl/00_PLATEAU_PAIRE_CLES_FIDO2_RP2350.stl) | `105.0 × 76.2 × 9.8 mm` | ~18.1 g |
| [`01_COQUE_BASSE_RP2350_USBA_KEYRING.stl`](./stl/01_COQUE_BASSE_RP2350_USBA_KEYRING.stl) | `49.0 × 34.2 × 9.8 mm` | ~5.3 g |
| [`02_CAPOT_TOUCHES_FLEX_BOOT_RESET.stl`](./stl/02_CAPOT_TOUCHES_FLEX_BOOT_RESET.stl) | `49.0 × 28.0 × 7.7 mm` | ~3.8 g |

---

## Réglages Slicer (FDM · buse `0,4 mm`)

- **Matériau :** PETG (conseillé) ou PLA
- **Couche :** `0,16`–`0,20 mm` · **Parois :** `3` périmètres (**Arachne**), `20 %` Gyroïde
- **1re couche :** `0,40 mm`, compensation pied d'éléphant `0,18 mm`
- **Supports :** aucun (`0 %`), face à plat sur `Z = 0,000 mm`.

<p align="center"><a href="https://blog.ravindra-job.fr">blog.ravindra-job.fr</a> · <a href="../README.md">Catalogue complet</a></p>

<!-- 3MF_PACK_KOBRA_S1_START -->
## Fichiers `.3mf` — Anycubic Kobra S1 (3 matériaux usine · 0 Popup · 0 % Support)

> **Catalogue visuel** : [`CATALOGUE.html`](./CATALOGUE.html) · **Matériau conseillé** : **PETG**

| Matériau | Profil Usine (0 Popup) | Fichier `.3mf` |
| :--- | :--- | :--- |
| 🟦 **PLA**  | `Anycubic PLA @Anycubic Kobra S1 0.4 nozzle` (`210/55 °C` · `150/220 mm/s`) | [`65_KOBRA_S1_PLA.3mf`](./3mf/65_KOBRA_S1_PLA.3mf) (`139 Ko`) |
| 🟧 **PETG** ⭐ | `Anycubic PETG @Anycubic Kobra S1 0.4 nozzle` (`230/75 °C` · `100/160 mm/s`) | [`65_KOBRA_S1_PETG.3mf`](./3mf/65_KOBRA_S1_PETG.3mf) (`138 Ko`) |
| ✨ **PLA Silk**  | `Anycubic PLA Silk @Anycubic Kobra S1 0.4 nozzle` (`230/55 °C` · `50 mm/s`) | [`65_KOBRA_S1_PLA_SILK.3mf`](./3mf/65_KOBRA_S1_PLA_SILK.3mf) (`138 Ko`) |
<!-- 3MF_PACK_KOBRA_S1_END -->
