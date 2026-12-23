# Ocena KLM: Navigacija po straneh z začetne strani

**Avtor:** Kris Škerget (@krisskerget)
**Testni scenarij:** [T1 – Navigacija po straneh z začetne strani](../testni-scenariji/scenarij-1-navigacija.md)

Uporabljeni časi operatorjev: K = 0,28 s, P = 1,1 s, B = 0,1 s (klik BB = 0,2 s), H = 0,4 s, M = 1,35 s, R = 0,5 s (nalaganje strani).

Predpostavka: na začetku je brskalnik odprt, roka uporabnika je na miški.

## Tabela

| Korak | Opis | Operatorji | Čas |
|---|---|---|---|
| 1 | Klik v naslovno vrstico, vnos naslova `krisskerget.github.io/Pekarna-Zrno` (34 znakov + 2× Shift za veliki črki), Enter | M + P + BB + H + M + 37K + R | 1,35 + 1,1 + 0,2 + 0,4 + 1,35 + 10,36 + 0,5 = **15,26 s** |
| 2 | Premik roke na miško in klik na gumb »Oglej si ponudbo« | H + M + P + BB + R | 0,4 + 1,35 + 1,1 + 0,2 + 0,5 = **3,55 s** |
| 3 | Klik na »Domov« v meniju | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0,5 = **3,15 s** |
| 4 | Klik na gumb »Vse poslovalnice« | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0,5 = **3,15 s** |
| 5 | Klik na »Domov« v meniju | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0,5 = **3,15 s** |

## Skupni predvideni čas

15,26 + 3,55 + 3,15 + 3,15 + 3,15 = **28,26 s**

## Komentar

Največ časa vzame 1. korak, vnos naslova strani (15,26 s, več kot polovica skupnega časa), predvsem zaradi 37 pritiskov tipk (10,36 s). Sama navigacija po strani je hitra: vsak prehod med stranmi traja okoli 3 s, ker je za vsakega potreben le en klik.

**Predlog izboljšave:** v README.md in v opis repozitorija na GitHubu dodamo klikljivo povezavo do objavljene strani. Uporabnik tako stran odpre z enim klikom (M + P + BB + R = 3,15 s) namesto z vnosom naslova, kar 1. korak skrajša za približno 12 s.
