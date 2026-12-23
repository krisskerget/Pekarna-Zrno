# Pekarna Zrno

Spletna stran za Pekarno Zrno, izmišljeno družinsko pekarno iz Maribora. Obiskovalcem predstavi ponudbo s cenami, delovni čas in poslovalnice ter obrazec za vprašanja in naročila za praznovanja. Stran je statična, narejena s HTML, CSS in JavaScriptom.

**Objavljena stran:** https://krisskerget.github.io/Pekarna-Zrno/

## Namestitev in zagon

Potrebuješ samo [Git](https://git-scm.com/) in sodoben brskalnik. Dodatnih knjižnic ni treba namestiti.

1. Prenesi projekt:

   ```bash
   git clone https://github.com/krisskerget/Pekarna-Zrno.git
   cd Pekarna-Zrno
   ```

   Brez Gita: na GitHubu klikni **Code → Download ZIP** in datoteko razširi.

2. Datoteko `index.html` odpri v brskalniku (dvoklik).

Če imaš nameščen Python 3, lahko stran zaženeš tudi na lokalnem strežniku:

```bash
python3 -m http.server 8000
```

Nato odpri http://localhost:8000. Strežnik ustaviš s `Ctrl + C`.

Za prikaz zemljevida na strani Kontakt je potrebna internetna povezava.

## Glavne funkcionalnosti

- **Domov** (`index.html`): predstavitev pekarne, izpostavljeni izdelki in delovni čas.
- **Ponudba** (`ponudba.html`): 9 izdelkov z opisi in cenami ter filtri po kategorijah (Kruh, Pecivo, Sladice).
- **Kontakt** (`kontakt.html`): obrazec za vprašanje ali naročilo za praznovanje, trije naslovi z delovnim časom in zemljevid.
- **Samodejna objava** na GitHub Pages z GitHub Actions.

Celoten načrt funkcionalnosti je v [FUNKCIONALNOSTI.md](FUNKCIONALNOSTI.md).

## Znane pomanjkljivosti

- Stran **O nas** (`o-nas.html`) še ne obstaja, zato povezava v meniju in gumb »Več o nas« vodita na napako 404.
- Kontaktni obrazec po oddaji pokaže zahvalo, sporočila pa nikamor ne pošlje, ker stran nima strežniškega dela.
- Prijava na e-novice v nogi samo ponovno naloži stran, e-naslov se ne shrani.
- Povezavi do Facebooka in Instagrama še ne vodita na prave profile.
- Namesto fotografij izdelkov so prikazana polja z imenom izdelka.
- Na telefonih sta meni in noga širša od zaslona, zato se stran pomika vodoravno.
- Samodejna objava se zažene le ob spremembi datotek `.html`. Po spremembi samo `style.css` jo je treba zagnati ročno v zavihku **Actions**.

## Testiranje

- [testni-scenariji](testni-scenariji/): testni scenariji za preverjanje funkcionalnosti
- [klm](klm/): ocene uporabnosti po metodi KLM

## Člani skupine

| Član | GitHub | Vloga |
|---|---|---|
| Kris Tian Škerget | [@krisskerget](https://github.com/krisskerget) | vodja |
| Val Špiljar | [@val627](https://github.com/val627) | član |
| Vid Ekart | [@videkart](https://github.com/videkart) | član |
