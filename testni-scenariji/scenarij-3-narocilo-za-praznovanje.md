# Testni scenarij: Naročilo za praznovanje prek kontaktnega obrazca

**Avtor:** Vid Ekart ([@videkart](https://github.com/videkart))

| Polje | Vsebina |
|---|---|
| **ID** | T3 |
| **Naslov** | Oddaja naročila za praznovanje prek kontaktnega obrazca |
| **Funkcionalnost** | F06 Kontaktni obrazec, F10 Naročilo za praznovanje |
| **Namen** | Preverjamo, ali lahko obiskovalec na strani Kontakt izpolni in odda obrazec za naročilo torte za praznovanje in ali stran po oddaji prikaže potrditev. |

## Predpogoji

- Računalnik z miško in tipkovnico ter internetno povezavo.
- Spletni brskalnik (npr. Google Chrome, Safari ali Firefox).
- V brskalniku je odprta začetna stran Pekarne Zrno: <https://krisskerget.github.io/Pekarna-Zrno/>
  (ali lokalno odprta datoteka `index.html` iz repozitorija).

## Testni podatki

| Polje | Vrednost |
|---|---|
| Ime in priimek | `Ana Novak` |
| E-naslov | `ana.novak@example.com` |
| Datum dogodka | `20. 3. 2027` |
| Sporočilo | `Čokoladna torta za 12 oseb` |

## Koraki

1. V navigacijskem meniju pod rjavo glavo strani kliknite povezavo **Kontakt**.
2. Počakajte, da se odpre stran z naslovom **Kontakt**. Na levi strani je okvir **Pišite nam**.
3. Pod napisom **Vrsta sporočila** kliknite krogec pred besedilom **Naročilo za praznovanje**.
4. Kliknite v prazno polje pod napisom **Ime in priimek** in vpišite `Ana Novak`.
5. Kliknite v polje pod napisom **E-naslov** in vpišite `ana.novak@example.com`.
6. Kliknite v polje pod napisom **Datum dogodka (za naročilo)** in s tipkovnico vpišite datum `20. 3. 2027`
   (v večini brskalnikov zaporedoma vpišete števke `20032027`).
7. Kliknite v večje polje pod napisom **Sporočilo** in vpišite `Čokoladna torta za 12 oseb`.
8. Kliknite gumb **Pošlji** pod poljem Sporočilo.

## Pričakovani rezultat

- Po 3. koraku je izbran krogec **Naročilo za praznovanje**, krogec **Vprašanje** pa ni več izbran.
- Po 8. koraku obrazec izgine, na njegovem mestu pa se v okvirju **Pišite nam** izpiše besedilo:
  **»Hvala za sporočilo! Odgovorili vam bomo v enem delovnem dnevu.«**
- Brskalnik ne prikaže nobenega opozorila o manjkajočem ali napačnem polju.
- Desni del strani (seznam **Poslovalnice** in zemljevid) ostane nespremenjen.

## Opombe

- Stran je statična, zato se sporočilo dejansko ne pošlje nikamor. Test preverja le delovanje obrazca na strani.
- Pri izbiri **Naročilo za praznovanje** je polje **Datum dogodka** obvezno. Če ga pustite praznega in kliknete **Pošlji**, mora brskalnik opozoriti, da polje ni izpolnjeno, obrazec pa se ne odda.
