# Krypto-Scanner (Papiergeld, Kraken-Regeln)

> **Kein echtes Geld.** Gerechnet wie bei Kraken: Kauf zum Briefkurs, Verkauf zum Geldkurs, 0,40 % Gebühr, Mindestordergrößen. Vergangene Ergebnisse garantieren nichts.

**Letzter Lauf:** 05.12.2026 17:57 · **seit** 25.11.2026 09:23 (10.4 Tage, 205 Läufe)

## Stand

| | Bot | BTC halten |
| --- | --- | --- |
| Wert | **7,50 €** | 7,43 € |
| seit Start (10,00 €) | **-25,0 %** | -25,7 % |
| Gebühren bisher | 0,35 € | |
| Trades | 10 | 1 |
| größter Zwischenverlust | -26,2 % | |

![Verlauf](verlauf.svg)

## Jetzt

**Bargeld** (7,50 €): Gerade erfüllt kein Coin die Kaufregel nach Kosten.

## Gewählte Strategie

**Momentum 72 h**, gewählt 05.12.2026 16:00 aus 12 Coins. Test der letzten 14 Tage nach Kosten:

| Strategie | Ergebnis | Trades | Zwischenverlust |
| --- | --- | --- | --- |
| **Momentum 72 h** | +9,6 % | 39 | -24,9 % |
| Momentum 24 h | +4,7 % | 53 | -32,1 % |
| Bargeld | +0,0 % | 0 | -0,0 % |
| Ausbruch 72 h | -9,8 % | 91 | -28,2 % |
| Momentum 6 h | -26,7 % | 141 | -53,7 % |
| BTC halten | -29,5 % | 7 | -36,2 % |
| Ausbruch 24 h | -33,7 % | 163 | -44,8 % |

## Ehrliche Prüfung (Walk-Forward)

Jeden Tag die Strategie gewählt, die in den 14 Tagen davor am besten war, und sie den Tag gehandelt (16 Tage, 10 Trades): **-14,2 %** gegen BTC halten -31,3 %, größter Zwischenverlust -27,8 %.

## Echtgeld-Freigabe: 🔴 noch nicht

- ❌ Mindestens 56 Tage Papierhandel: 10.4 Tage
- ❌ Mindestens 30 Trades: 10 Trades
- ❌ Nach allen Kosten im Plus: -25,0 %
- ✅ Besser als BTC halten: -25,0 % gegen -25,7 %
- ✅ Größter Zwischenverlust höchstens 30 %: -26,2 %
- ✅ Walk-Forward-Test besser als BTC halten: -14,2 % gegen -31,3 %

Auch bei Grün: nur Geld einsetzen, dessen Verlust du verkraftest, klein anfangen und weiter mitschreiben. Echte Orders sind nicht eingebaut.

## Letzte Trades

| Verkauf | Coin | Kauf → Verkauf | Grund | Ergebnis |
| --- | --- | --- | --- | --- |
| 12-05 15:16 | ZEC | 749.533 → 727.215 | Wechsel (Momentum 72 h) | −0,29 € |
| 12-05 11:26 | ALGO | 0.09882 → 0.09609 | Wechsel (Momentum 72 h) | −0,29 € |
| 12-05 02:02 | ZEC | 850.792 → 749.274 | Stop 10 % unter Hoch (850.792 €) | −1,17 € |
| 12-04 18:31 | STRK | 0.03294 → 0.03104 | Wechsel (Bargeld) | −0,65 € |
| 12-04 09:53 | ZEC | 840.309 → 838.109 | Wechsel (Bargeld) | −0,11 € |

## Ereignisse

- 05.12.2026 17:57: Beobachte 40 Coins (Kraken, Euro, liquide)
- 05.12.2026 16:16: STRK: 7.50 € reichen nicht für die Kraken-Mindestorder (200.0 STRK ≈ 8.49 €)
- 05.12.2026 16:16: Verkauf ZEC zu 727.215 € – Wechsel (Momentum 72 h), Ergebnis -0.29 €
- 05.12.2026 12:26: Kauf 0.0103583 ZEC zu 749.533 € (Gebühr 0.03 €)
- 05.12.2026 12:26: Verkauf ALGO zu 0.09609 € – Wechsel (Momentum 72 h), Ergebnis -0.29 €
- 05.12.2026 11:28: Beobachte 40 Coins (Kraken, Euro, liquide)
- 05.12.2026 08:22: Kauf 81.447 ALGO zu 0.09882 € (Gebühr 0.03 €)
- 05.12.2026 05:03: Beobachte 40 Coins (Kraken, Euro, liquide)
- 05.12.2026 03:02: Verkauf ZEC zu 749.274 € – Stop 10 % unter Hoch (850.792 €), Ergebnis -1.17 €
- 04.12.2026 23:27: Kauf 0.0108281 ZEC zu 850.792 € (Gebühr 0.04 €)

## Beobachtete Coins (40)

BTC, ETH, SOL, XRP, ZEC, HYPE, NEAR, SUI, LINK, AVAX, DOGE, ALGO …

Alle Kraken-Paare in Euro mit mindestens 250.000 € Tagesumsatz und höchstens 0,5 % Spread, ohne Stablecoins. Regeln: [krypto/STRATEGIEN.md](https://github.com/ftp2y8tcgy-max/Rich/blob/main/krypto/STRATEGIEN.md)
