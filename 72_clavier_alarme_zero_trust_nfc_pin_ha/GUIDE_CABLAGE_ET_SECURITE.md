# Guide d'Ingénierie, Sécurité & Câblage — Clavier d'Alarme Zero-Trust (`#72`)

## 1. Clarification cruciale sur ton historique AliExpress (« l'empreinte »)
Dans ton historique AliExpress complet (`100` références vérifiées), le module que nous avions utilisé comme « faux scanner d'empreinte » sur le Gantelet G1 est le **`TTP223`** (`lot de 50`, payé le `18/12/2026`).
- **Attention sécurité :** le **`TTP223` est un capteur tactile capacitif** (il détecte n'importe quel doigt ou objet conducteur à travers `1–3 mm` de plastique). **Il ne lit PAS les empreintes digitales** → **ne jamais l'utiliser comme facteur biométrique d'alarme !**
- **En revanche, c'est une arme secrète géniale pour notre clavier :** caché derrière `1,6 mm` de plastique (invisible de l'extérieur !), il sert de **touche secrète de réveil** — sans poser le pouce 1 s à l'endroit caché, le clavier refuse toute saisie !
- **Pour une vraie biométrie plus tard (Vague 2, `~12 €`) :** prends un capteur capacitif rond **Grow `R503` (ou `R503-S`)** (`UART 3,3 V`, anneau LED RGB, natif dans ESPHome via `fingerprint_grow`). On réserve déjà ses **3 broches (`GPIO47/48/42`)** dans le firmware et un **bouchon `Ø 19,2 mm`** dans le boîtier 3D !

---

## 2. Zigbee sur ESP32 vs ESPHome Chiffré (Wi-Fi `5 GHz` / Ethernet PoE) : Arbitrage CTO

Tu as **largement assez de cartes** dans ton inventaire :
- **Zigbee 3.0 / Thread (`802.15.4`) :** `2× ESP32-C6 SuperMini` · `1× ESP32-H2 SuperMini` · `3× ESP32-C5-N4` (`6` cartes).
- **Wi-Fi / Haute capacité GPIO :** `2× ESP32-S3 N16R8 (44 pins)` · `1× ESP32-WROOM-32D` · `4× ESP32-C3 OLED` · `3× ESP32-C3 SuperMini`.
- **Ethernet filaire (anti-brouillage absolu) :** `1× ESP32-S3 ETH PoE (W5500)` · `1× WT32-ETH01`.

| Critère sécurité / technique | **Option A : Zigbee 3.0 sur `ESP32-C6` / `C5`** (`IAS ACE 0x0501`) | **Option B (⭐ RECOMMANDÉE) : `ESP32-S3 N16R8` (ou `ESP32-C5` `5 GHz`) + ESPHome Noise** | **Option C (🏆 BUNKER ANTI-JAMMING) : `ESP32-S3 ETH PoE` Filaire + ESPHome Noise** |
| :--- | :--- | :--- | :--- |
| **Broches GPIO dispo** | `C6 SuperMini` = **`11` pins** (trop juste pour `4×4 + RC522 + OLED + Tamper`, nécessite un expanseur `PCF8574`) · `C5` = `~20` pins | **`24` GPIOs propres** sur `S3 N16R8` → **100 % câblé en direct, zéro composant à racheter !** | Filaire RJ45 PoE (nécessite 1 câble RJ45 dans l'entrée) |
| **Chiffrement & Secret PIN** | Clé réseau Zigbee **partagée** par tous les capteurs ; le cluster `IAS ACE` envoie le code dans la trame ZCL | **Chiffrement `Noise` (`Curve25519 + ChaCha20-Poly1305`) dédié** par appareil + **Zéro PIN stocké dans la flash ESP32** | Idem + **0 % radio** (impossible à écouter ou brouiller !) |
| **Résistance au brouillage (`Jamming`)** | Bande `2,4 GHz` (brouillable en même temps que le Wi-Fi `2,4 GHz`) | Sur `ESP32-C5-N4` : **Wi-Fi `5 GHz`** (échappe aux brouilleurs `2,4 GHz` classiques !) | **100 % INBROUILLABLE** (câble RJ45) + alimenté par switch PoE sur ton onduleur `RACK1` ! |
| **Fiabilité & Maintenance** | Stack `ESP-Zigbee-SDK` + custom converter Zigbee2MQTT complexe à maintenir | **ESPHome natif** : OTA signée, sync état `Alarmo` temps réel, `1` seul fichier YAML | Idem, stabilité industrielle |

> **Verdict :** construis le prototype immédiatement sur **`ESP32-S3 N16R8` (`44 pins`)** (ou **`ESP32-C5-N4`** en `5 GHz`) sous **ESPHome chiffré + `UPS 18650 5V`**. Et si tu peux passer un câble Ethernet jusqu'à l'entrée, bascule le même code sur ton **`ESP32-S3 ETH PoE`** → niveau bunker **0 % brouillable**.
> *(Note : si tu veux quand même un vrai fallback Zigbee ultra-simple en parallèle, tu peux flasher un `ESP32-C6` uniquement avec `RC522` ou un capteur d'ouverture Zigbee — mais pour le clavier principal `4×4 + NFC + OLED + Tamper + R503`, ESPHome chiffré est très nettement supérieur en sécurité.)*

---

## 3. Architecture de Sécurité « Zero-Trust » (6 couches de défense)

1. **Zero-Knowledge (Zéro secret dans l'ESP32) :** l'ESP32 ne connaît **NI le code PIN**, **NI les badges autorisés**, **NI le code contrainte**. Si un intrus arrache le clavier et dump la flash (`esptool`), il ne trouve **aucun secret d'alarme**. Toute validation se fait côté Home Assistant (sur votre serveur Home Assistant).
2. **2FA Matériel sans téléphone + Mode Secours :**
   - **Quotidien (sans tel) :** **Badge NFC (`NTAG215` porte-clés / `Chameleon Ultra`) + Code PIN (`4–6` chiffres)**. Un badge cloné seul ne fait rien ; un PIN épié seul ne fait rien.
   - **Secours absolu (ni tel, ni badge) :** **Touche secrète `TTP223` cachée (`1 s`) + Super-PIN long (`8` chiffres)** — ou **Empreinte `Grow R503` + PIN** une fois le capteur ajouté !
3. **Anti-arrachement Fail-Safe (`KW11-3Z` câblé en `COM + NO`, levier appuyé au mur) :** quand le boîtier est verrouillé sur sa platine murale, le levier du micro-switch est **enfoncé** → le contact `COM–NO` est **FERMÉ (`LOW = OK`)**. Arrachement du boîtier (levier relâché) **OU** coupure du fil = circuit ouvert (`HIGH` par pull-up) → **alarme déclenchée à `0 s` sans délai d'entrée** !
4. **Code Contrainte Silencieux (`Duress PIN`) :** si quelqu'un te menace pour désarmer l'alarme, tu tapes ton code contrainte. Le clavier affiche **VERT + bip normal** et coupe la sirène locale pour te mettre en sécurité, pendant que Home Assistant envoie une **alerte silencieuse critique** + snapshots caméras !
5. **Anti-Bruteforce matériel + serveur :** au bout de **`3` tentatives invalides**, Home Assistant verrouille le clavier pendant **`5 minutes`**, déclenche un flash rouge + bip d'erreur et envoie une photo de la caméra d'entrée sur ton téléphone.
6. **Résilience coupure courant (`UPS 18650 5V 3A`) :** le clavier tourne sur `1` ou `2× 18650` secourus (`24–48 h` d'autonomie) et remonte immédiatement à Home Assistant toute **coupure du `5 V` secteur** (détectée sur `GPIO2`) avant même que quelqu'un ne touche à la porte !

---

## 4. BOM (100 % pièces déjà payées dans tes commandes AliExpress !)

| Rôle | Composant déjà dans ton stock / colis | Quantité |
| :--- | :--- | :-: |
| Cerveau principal | **`ESP32-S3 DevKitC-1 N16R8 (44 pins)`** *(ou `ESP32-C5-N4` 5 GHz)* | `1` |
| Saisie code PIN | **`Clavier Matriciel PCB 4×4`** (`43 × 39 mm`, 16 touches rigides) | `1` |
| Lecteur Badge NFC | **`MFRC522 MINI` (`13,56 MHz SPI 3,3 V`)** + badges `NTAG215` / `UID` | `1` |
| Affichage retour état | **`Écran OLED 0,91" 128×32 I2C SSD1306`** (`38 × 12 mm`) | `1` |
| Anti-arrachement mural | **`Micro-switch levier KW11-3Z`** (câblé **`COM + NO`**, fermé quand appuyé au mur = fail-safe !) | `1` |
| Touche secrète cachée | **`Capteur tactile capacitif TTP223`** (collé derrière paroi `1,6 mm`) | `1` |
| Barre LED statut | **`Barrette 8-bit WS2812B 5050`** (`53,5 × 10 mm`) + `R = 330 Ω` | `1` |
| Alimentation secourue | **`Module UPS 18650 USB-C 5V 3A`** + `1` ou `2×` accu `18650` | `1` |
| Feedback sonore | Mini buzzer passif `5 V` + transistor `S8050`/`2N2222` (lot `200× TO-92`) + `1 kΩ` *(ou `DY-SV17F` vocal !)* | `1` |
| Monitoring secteur/bat | `2×` résistances `100 kΩ` (VBAT) + `2×` `10 kΩ` (détection `5 V` USB-C secteur) | `4` |
| *(Option Vague 2)* | **Vrai capteur biométrique capacitif `Grow R503` / `R503-S`** (`Ø 19 mm`, `~12 €`) | *(opt.)* |

---

## 5. Table de Câblage GPIO Certifiée (`ESP32-S3 N16R8` — 0 Strapping Pin · 0 Conflit PSRAM)

> **Broches strictement BANNIES et laissées libres :** `GPIO0`, `GPIO3`, `GPIO19/20` (USB), `GPIO35/36/37` (PSRAM Octal), `GPIO38` (LED interne), `GPIO43/44` (UART0), `GPIO45/46`.

| Fonction | Broches `ESP32-S3 N16R8` | Raccordement exact | Alim / Précaution |
| :--- | :--- | :--- | :--- |
| **Clavier `4×4` Lignes** | `GPIO4, GPIO5, GPIO6, GPIO7` | `R1, R2, R3, R4` | Passif (`INPUT_PULLUP`) |
| **Clavier `4×4` Colonnes** | `GPIO15, GPIO16, GPIO17, GPIO18` | `C1, C2, C3, C4` | Passif |
| **`RC522 MINI` (SPI)** | `SCK=GPIO12`, `MISO=GPIO13`, `MOSI=GPIO11`, `CS=GPIO10`, `RST=GPIO14` | Fils courts (`< 8 cm`), `CS` + `10 kΩ` pull-up recommandé | **`3,3 V` STRICT ! (JAMAIS 5 V)** + condo `100 µF` sur `3V3/GND` |
| **`OLED 0,91"` (I2C)** | `SDA=GPIO8`, `SCL=GPIO9` | Adresse `0x3C` (`128×32`) | `3,3 V` |
| **Tamper `KW11-3Z` (Fail-Safe)** | `GPIO21` → `COM`, `GND` → **`NO`** | Levier appuyé contre mur = contact fermé (`LOW = OK`) ; arrachement ou fil coupé = ouvert (`HIGH = ALARME !`) | `INPUT_PULLUP` |
| **Touche secrète `TTP223`** | `I/O → GPIO39` | Collé à l'intérieur contre paroi `1,6 mm` (mode momentané par défaut) | `3,3 V` |
| **Barre `WS2812B 8-bit`** | `DIN → R 330 Ω → GPIO40` | `VCC = 5 V` (sortie `UPS 18650`), `GND` commun | Brider luminosité `≤ 40 %` |
| **Buzzer RTTTL (PWM)** | `GPIO41` → `R 1 kΩ` → Base `S8050`/`2N2222` → Buzzer `5 V` | Retour sonore bips touches + alerte compte à rebours | `5 V` |
| **Mesure Batterie `18650`** | `GPIO1` (`ADC1_CH0`) | Point milieu pont **`100 kΩ + 100 kΩ`** sur `B+ / GND` de l'`UPS` | Max `2,1 V` (`< 3,3 V`) |
| **Détection Secteur `5 V`** | `GPIO2` | Point milieu pont **`10 kΩ + 10 kΩ`** sur le `+5 V` **avant** l'`UPS` | `2,5 V` = Secteur OK · `0 V` = Coupure ! |
| **Port `Grow R503` (Vague 2)** | `TX=GPIO47`, `RX=GPIO48`, `WAKE=GPIO42` | Prêt à brancher dès réception du capteur d'empreinte `R503` ! | **`3,3 V` STRICT** |
