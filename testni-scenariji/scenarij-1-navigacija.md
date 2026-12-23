# Testni scenarij: Navigacija po straneh z začetne strani

**Avtor:** Kris Škerget (@krisskerget)

| | |
|---|---|
| **ID** | T1 |
| **Naslov** | Navigacija po straneh z začetne strani |
| **Namen** | Preverjamo, ali gumba »Oglej si ponudbo« in »Vse poslovalnice« na začetni strani ter povezava »Domov« v meniju odprejo pravilne strani. |
| **Predpogoji** | Računalnik z miško, tipkovnico in internetno povezavo. Odprt spletni brskalnik (npr. Google Chrome). Stran je objavljena na naslovu https://krisskerget.github.io/Pekarna-Zrno/ |

## Koraki za izvedbo testa

1. Z miško klikni v naslovno vrstico brskalnika, vpiši `krisskerget.github.io/Pekarna-Zrno` in pritisni tipko Enter.
2. Na začetni strani v okvirju z naslovom »Sveže pečeno vsak dan« klikni gumb **»Oglej si ponudbo«**.
3. V meniju pod glavo strani klikni povezavo **»Domov«**.
4. Na začetni strani v okvirju z naslovom »Delovni čas« klikni gumb **»Vse poslovalnice«**.
5. V meniju pod glavo strani klikni povezavo **»Domov«**.

## Pričakovani rezultat

| Po koraku | Pričakovani rezultat |
|---|---|
| 1 | Odpre se začetna stran. Zavihek brskalnika ima naslov »Pekarna Zrno – Domov«, na strani je okvir z naslovom »Sveže pečeno vsak dan«. |
| 2 | Odpre se stran Ponudba. Zavihek ima naslov »Pekarna Zrno – Ponudba«, pod menijem je naslov »Ponudba« in gumbi »Vse«, »Kruh«, »Pecivo«, »Sladice«. |
| 3 | Ponovno se odpre začetna stran z okvirjem »Sveže pečeno vsak dan«. |
| 4 | Odpre se stran Kontakt. Zavihek ima naslov »Pekarna Zrno – Kontakt«, na strani je razdelek »Poslovalnice« s tremi poslovalnicami: »Poslovalnica Center«, »Poslovalnica Tabor« in »Poslovalnica Tezno«. |
| 5 | Ponovno se odpre začetna stran z okvirjem »Sveže pečeno vsak dan«. |

Test je uspešen, če se po vsakem koraku prikaže pričakovana stran.
