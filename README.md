# Bro Tour — Kännikierros 🥏

Frisbeegolfin best-shot paripelin hupiversio selaimessa. Jokaisen väylän alussa pyöräytetään
onnenpyörää (globaali sääntö = heittotyyli), jokainen pari saa satunnaisen buffi/nerffi-kortin, ja
väylän lopuksi merkataan tulos suhteessa paariin. Lopuksi tulostaulu + väyläkohtainen scorecard.

## Ajo paikallisesti

Sovellus on yksi itsenäinen `index.html` (vanilla HTML/CSS/JS, ei riippuvuuksia, ei buildia).

```
python3 -m http.server 8000
```

→ avaa selaimessa `http://localhost:8000`. Toimii myös avaamalla `index.html` suoraan.

## Julkaisu

Staattinen sivu, sopii GitHub Pagesiin: repon Settings → Pages → julkaise `main`-haarasta (root).

## Sisällön muokkaus

Säännöt ja kortit ovat `index.html`:n alussa vakioina:
- `GLOBAL_RULES` — onnenpyörän lohkot (heittotyylit)
- `PERSONAL_CARDS` — parikortit muodossa `{ type: "buff" | "nerf", text: "..." }`

Pelitila tallentuu selaimen `localStorage`en.
