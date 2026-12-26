# #72 — Clavier d'Alarme Zero-Trust (ESP32-S3 + NFC PN532 + PIN + Biométrie + Alarmo HA)

> **Catalogue visuel** : [`CATALOGUE.html`](./CATALOGUE.html) · **Architecture & Sécurité** : [`GUIDE_CABLAGE_ET_SECURITE.md`](./GUIDE_CABLAGE_ET_SECURITE.md) · **Blog** : [blog.ravindra-job.fr](https://blog.ravindra-job.fr)

![Clavier d'Alarme Zero-Trust](./images/preview_01.jpg)

Clavier d'alarme mural **Zero-Knowledge** pour **Home Assistant / Alarmo** : aucun code PIN ni UID de badge n'est stocké dans l'ESP32-S3 (communication chiffrée `Noise Curve25519 + ChaCha20-Poly1305` via ESPHome, réveil capacitif discret TTP223, anti-arrachement tamper, code contrainte silencieux, compatibilité lecteur empreinte UART R503/AS608).

## Fichiers inclus

- Firmware ESPHome : [`firmware/clavier_alarme_s3_esphome.yaml`](./firmware/clavier_alarme_s3_esphome.yaml)
- Automatisation Home Assistant / Alarmo : [`home_assistant/alarmo_clavier_zero_trust.yaml`](./home_assistant/alarmo_clavier_zero_trust.yaml)
- Guide câblage, sécurité & comparatif Zigbee vs ESPHome : [`GUIDE_CABLAGE_ET_SECURITE.md`](./GUIDE_CABLAGE_ET_SECURITE.md)
- Cahier des charges boîtier 3D (prêt pour concours CAO) : [`PROMPT_CAHIER_DES_CHARGES_3D_MULTI_IA.md`](./PROMPT_CAHIER_DES_CHARGES_3D_MULTI_IA.md)

---
*Création open-source — [blog.ravindra-job.fr](https://blog.ravindra-job.fr)*
