# Ocena KLM: Naročilo za praznovanje prek kontaktnega obrazca

**Avtor:** Vid Ekart ([@videkart](https://github.com/videkart))
**Ocenjeni scenarij:** [T3 – Naročilo za praznovanje](../testni-scenariji/scenarij-3-narocilo-za-praznovanje.md)

## Uporabljeni operatorji

| Operator | Pomen | Čas |
|---|---|---|
| K | pritisk tipke | 0,28 s |
| P | premik miške na cilj | 1,1 s |
| B | pritisk ali spust gumba miške (klik = BB = 0,2 s) | 0,1 s |
| H | premik roke med miško in tipkovnico | 0,4 s |
| M | miselna priprava | 1,35 s |
| R | odziv sistema | izmerjeno |

Predpostavke:
- Uporabnik začne na začetni strani z roko na miški.
- Pred vsakim novim dejanjem (iskanje gumba ali polja, začetek tipkanja) uporabnik potrebuje miselno pripravo (M).
- Odziv sistema (R) pri odprtju strani Kontakt je približno 0,3 s, pri prikazu zahvale po oddaji pa približno 0,1 s, ker je stran statična in se ne nalaga s strežnika.

## Tabela

| Korak | Opis | Operatorji | Čas |
|---|---|---|---|
| 1 | Klik na **Kontakt** v meniju in nalaganje strani | M P B B R(0,3) | 2,95 s |
| 2 | Klik na **Naročilo za praznovanje** | M P B B | 2,65 s |
| 3 | Klik v polje **Ime in priimek** in vpis `Ana Novak` (9 znakov) | M P B B H M 9K | 6,92 s |
| 4 | Klik v polje **E-naslov** in vpis `ana.novak@example.com` (21 znakov) | H M P B B H M 21K | 10,68 s |
| 5 | Klik v polje **Datum dogodka** in vpis `20032027` (8 znakov) | H M P B B H M 8K | 7,04 s |
| 6 | Klik v polje **Sporočilo** in vpis `Čokoladna torta za 12 oseb` (26 znakov) | H M P B B H M 26K | 12,08 s |
| 7 | Klik na gumb **Pošlji** in prikaz zahvale | H M P B B R(0,1) | 3,15 s |

Izračun po korakih:
- Korak 1: 1,35 + 1,1 + 0,2 + 0,3 = 2,95 s
- Korak 2: 1,35 + 1,1 + 0,2 = 2,65 s
- Korak 3: 1,35 + 1,1 + 0,2 + 0,4 + 1,35 + 9 × 0,28 = 6,92 s
- Korak 4: 0,4 + 1,35 + 1,1 + 0,2 + 0,4 + 1,35 + 21 × 0,28 = 10,68 s
- Korak 5: 0,4 + 1,35 + 1,1 + 0,2 + 0,4 + 1,35 + 8 × 0,28 = 7,04 s
- Korak 6: 0,4 + 1,35 + 1,1 + 0,2 + 0,4 + 1,35 + 26 × 0,28 = 12,08 s
- Korak 7: 0,4 + 1,35 + 1,1 + 0,2 + 0,1 = 3,15 s

## Skupni predvideni čas

**45,47 s ≈ 45,5 sekunde**

## Komentar

**Največ časa vzame izpolnjevanje polj** (koraki 3–6, skupaj 36,7 s). Najdaljši posamezni korak je vpis sporočila (12,08 s), sledi vpis e-naslova (10,68 s). Tipkanje samo po sebi je neizogibno, veliko časa pa gre tudi za preklapljanje med miško in tipkovnico: pri vsakem novem polju mora uporabnik roko premakniti na miško (H), poiskati polje (M, P), klikniti (B B) in se vrniti na tipkovnico (H). To je pri treh poljih skupaj približno 10 s.

**Predlog izboljšave:** ko uporabnik izbere vrsto sporočila, naj se kazalec samodejno postavi v polje **Ime in priimek**, ob polju pa naj bo kratek namig, da se med polji premika s tipko **Tab** in obrazec odda s tipko **Enter**. Tako uporabnik po izbiri vrste ostane na tipkovnici:

| Korak | Operatorji | Čas |
|---|---|---|
| 3–7 (izboljšano) | H M 9K, M K 21K, M K 8K, M K 26K, K R(0,1) | 24,94 s |

Izračun: 0,4 + 4 × 1,35 + (9 + 1 + 21 + 1 + 8 + 1 + 26 + 1) × 0,28 + 0,1 = 24,94 s.

Skupni čas bi se s tem zmanjšal s **45,5 s** na približno **30,5 s** (2,95 + 2,65 + 24,94), torej za približno tretjino.
