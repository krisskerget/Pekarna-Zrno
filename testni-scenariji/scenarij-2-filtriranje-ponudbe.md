# Testni scenarij 2: Filtriranje ponudbe po kategorijah

**Avtor:** Val Špiljar ([@val627](https://github.com/val627))

| | |
|---|---|
| **ID testa** | T2 |
| **Naslov** | Filtriranje ponudbe po kategorijah |
| **Funkcionalnost** | F11 – Filtriranje izdelkov ([FUNKCIONALNOSTI.md](../FUNKCIONALNOSTI.md)) |
| **Stran** | `ponudba.html` |

## Namen

Preverjamo, ali gumbi **Vse**, **Kruh**, **Pecivo** in **Sladice** na strani Ponudba prikažejo samo izdelke izbrane kategorije in ali je izbrani gumb vidno označen.

## Predpogoji

- Projekt je prenesen na računalnik (navodila so v [README.md](../README.md)).
- V brskalniku z vklopljenim JavaScriptom je odprta domača stran `index.html`.
- Okno brskalnika je razpeto čez cel zaslon.
- Prijava in dodatni testni podatki niso potrebni, izdelki so že na strani.

## Koraki

1. V meniju pod glavo strani klikni **Ponudba**.
2. Preveri, da je označen gumb **Vse** in da je prikazanih vseh 9 izdelkov.
3. Nad izdelki klikni gumb **Kruh**.
4. Primerjaj prikazane izdelke s spodnjo tabelo (vrstica Kruh).
5. Klikni gumb **Pecivo**.
6. Primerjaj prikazane izdelke s tabelo (vrstica Pecivo).
7. Klikni gumb **Sladice**.
8. Primerjaj prikazane izdelke s tabelo (vrstica Sladice).
9. Klikni gumb **Vse**.
10. Preveri, da je spet prikazanih vseh 9 izdelkov.

## Pričakovani rezultat

| Korak | Izbrani gumb | Število izdelkov | Prikazani izdelki |
|---|---|---|---|
| 2 | Vse | 9 | vsi izdelki iz spodnjih treh vrstic |
| 4 | Kruh | 3 | Domači pšenični kruh, Kruh z drožmi, Kruh s semeni |
| 6 | Pecivo | 3 | Rogljič z maslom, Slana presta, Burek s sirom |
| 8 | Sladice | 3 | Prekmurska gibanica, Krof z marelično marmelado, Orehova potica |
| 10 | Vse | 9 | vsi izdelki |

- Izbrani gumb ima rjavo ozadje in bel napis, ostali trije so beli.
- Izdelki drugih kategorij se skrijejo brez ponovnega nalaganja strani.

Test je **uspešen**, če se v vseh korakih ujemajo izbrani gumb, število in imena izdelkov. Če se v katerem koraku ne ujemajo, je test **neuspešen**.
