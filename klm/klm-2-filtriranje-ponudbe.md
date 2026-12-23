# Ocena KLM 2: Filtriranje ponudbe po kategorijah

**Avtor:** Val Špiljar ([@val627](https://github.com/val627))
**Scenarij:** [T2 – Filtriranje ponudbe po kategorijah](../testni-scenariji/scenarij-2-filtriranje-ponudbe.md)

## Predpostavke

- Uporabnik ima roko že na miški in ne uporablja tipkovnice, zato operatorjev **H** in **K** ni.
- Klik je pritisk in spust gumba miške: **BB** = 0,2 s.
- Pred vsakim klikom in pri vsakem preverjanju rezultata je ena miselna priprava **M**.
- Odziv sistema **R** je izmerjen v brskalniku Chrome na lokalno zagnani strani: nalaganje strani Ponudba povprečno 0,03 s (10 meritev), preklop filtra povprečno 0,01 s (40 meritev).

Uporabljeni časi: M = 1,35 s, P = 1,1 s, B = 0,1 s.

## Tabela

| Korak | Opis | Operatorji | Čas |
|---|---|---|---:|
| 1 | Klik na **Ponudba** v meniju | M P BB R | 2,68 s |
| 2 | Preverjanje, da je prikazanih vseh 9 izdelkov | M | 1,35 s |
| 3 | Klik na **Kruh** | M P BB R | 2,66 s |
| 4 | Preverjanje izdelkov | M | 1,35 s |
| 5 | Klik na **Pecivo** | M P BB R | 2,66 s |
| 6 | Preverjanje izdelkov | M | 1,35 s |
| 7 | Klik na **Sladice** | M P BB R | 2,66 s |
| 8 | Preverjanje izdelkov | M | 1,35 s |
| 9 | Klik na **Vse** | M P BB R | 2,66 s |
| 10 | Preverjanje, da je spet prikazanih vseh 9 izdelkov | M | 1,35 s |
| | **Skupaj** | **10 M + 5 P + 10 B + 5 R** | **20,07 s** |

## Skupni predvideni čas

| Operator | Izračun | Čas | Delež |
|---|---|---:|---:|
| M | 10 × 1,35 s | 13,50 s | 67 % |
| P | 5 × 1,1 s | 5,50 s | 27 % |
| B | 10 × 0,1 s | 1,00 s | 5 % |
| R | 0,03 s + 4 × 0,01 s | 0,07 s | < 1 % |
| **Skupaj** | | **20,07 s** | |

## Komentar

Največ časa vzame miselna priprava (13,50 s oziroma 67 %), ker se mora uporabnik pred vsakim klikom odločiti in po njem preveriti prikazane izdelke. Sledi premikanje miške, odziv strani pa je zanemarljiv.

**Predlog izboljšave:** na domačo stran dodamo neposredne povezave Kruh, Pecivo in Sladice, ki odprejo Ponudbo z že izbranim filtrom. Kdor išče samo kruh, zdaj potrebuje korake 1–4 (8,04 s). Z neposredno povezavo bi zadoščala en klik in eno preverjanje (približno 4,03 s), torej bi prihranil okoli 4 s oziroma polovico časa.
