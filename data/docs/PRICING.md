# Pricing composants — FACOM SCANDIAG® DX.TSCANPB

> Relevé le 2026-06-29 — prix unitaires pour 1 prototype, hors TVA, hors frais de port.
> Source principale : [LCSC Electronics](https://www.lcsc.com) (USD) — 1 USD ≈ 0,92 EUR

---

## Tableau des prix

| Composant | Référence | Prix ×1 | ≈ EUR | Fournisseur | Stock | Lien |
|---|---|---|---|---|---|---|
| MCU ARM Cortex-M4 | STM32F429NIH6 | $17,61 | ~16 € | LCSC | ✅ 801 unités | [lcsc.com](https://www.lcsc.com/product-detail/C710318.html) |
| SDRAM 8MB | IS42S16400J-7TLI | $5,53 | ~5 € | LCSC | ✅ en stock | [lcsc.com](https://www.lcsc.com/product-detail/C2979137.html) |
| SDRAM 8MB (alt. rapide) | IS42S16400J-5TL-TR | $1,80 | ~1,65 € | LCSC | ✅ en stock | [lcsc.com](https://www.lcsc.com/product-detail/C2062779.html) |
| Chargeur Li-ion | BQ24074RGTT | $1,53 | ~1,40 € | LCSC | ✅ en stock | [lcsc.com](https://www.lcsc.com/search?q=BQ24074) |
| Driver laser LED | LM3409MY/NOPB | $1,39 | ~1,28 € | LCSC | ✅ Other Suppliers | [lcsc.com](https://www.lcsc.com/search?q=LM3409) |
| Pont redresseur (équiv. RB151) | B10S | $0,31 | ~0,28 € | LCSC | ✅ en stock | [lcsc.com](https://www.lcsc.com/search?q=B10S+bridge+rectifier) |
| Module Bluetooth 2.0 EDR | WT12A | ~15–25 € | ~15–25 € | eBay / stock ancien | ⚠️ EOL discontinué | [silabs.com](https://www.silabs.com/wireless/bluetooth/classic-bluetooth-modules/device.wt12a-a-ai6) |
| Batterie Li-Po 3.7V 620mAh | LP602248 | ~2–5 € | ~2–5 € | AliExpress | ✅ génériques | [aliexpress.com](https://fr.aliexpress.com/w/wholesale-LP602248-lipo-battery.html) |
| Capteur caméra CMOS 1MP | OV9282 (probable) | ~5–15 € | ~5–15 € | Arducam / spécialisés | ⚠️ non standard | [arducam.com](https://www.arducam.com/product/arducam-ov9282-mipi-camera/) |

---

## Total estimé — 1 prototype

| Catégorie | Coût |
|---|---|
| Composants confirmés (LCSC) | ~25 € |
| WT12A (module BT EOL) | ~15–25 € |
| Batterie + caméra | ~7–20 € |
| **TOTAL composants PCB** | **~47–70 €** |
| PCB 2 couches (JLCPCB ×5) | ~5–10 € |
| ST-Link V2 (flash SWD) | ~8–15 € |
| OLED I²C 128×64 (option) | ~3–5 € |
| **TOTAL prototype complet** | **~63–100 €** |

---

## Notes

- **WT12A** : composant EOL (Silicon Labs a arrêté la gamme WT12). Pour un nouveau projet, remplacer par **ESP32-WROOM (BT Classic)** à ~2 € ou **HC-05** à ~3 €.
- **STM32F429NIH6** : représente ~30% du coût total. Alternative moins chère : STM32F405RGT6 (~6 $) si DCMI non requis.
- **IS42S16400J** : prix variable selon le grade de vitesse (-5, -6, -7 ns). Le -7TLI (~$5,53) est le grade standard.
- **OV9282** : non disponible sur distributeurs standards (Digikey/Mouser/LCSC). Sourçage via modules Arducam (~15 €) ou Alibaba directement chez OmniVision.
- **LP602248** : référence OEM batterie — équivalents génériques disponibles sur AliExpress (~2–4 €).
- Pont redresseur **RB151** (Vishay) : équivalent **B10S** ou **MB10S** sur LCSC à partir de $0,12.

---

## Liens distributeurs

| Distributeur | URL | Notes |
|---|---|---|
| LCSC Electronics | https://www.lcsc.com | Meilleurs prix composants passifs + MCU |
| DigiKey France | https://www.digikey.fr | Stock garanti, livraison rapide |
| Mouser France | https://www.mouser.fr | Gros stock TI / ST / Silicon Labs |
| AliExpress | https://fr.aliexpress.com | Batteries, modules génériques |
| Arducam | https://www.arducam.com | Modules caméra OmniVision |
| JLCPCB | https://jlcpcb.com | PCB + assemblage (intégré LCSC) |
