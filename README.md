# Dental Zdravlje — sajt ordinacije

Statični jednostranični sajt. Bez build koraka: `index.html` + folder `images/`.

## Objava na GitHub Pages
1. Napravite repozitorijum i prebacite sadržaj ovog foldera u root (`index.html` mora biti u root-u).
2. Settings → Pages → Source: `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. Sajt je dostupan na `https://<korisnik>.github.io/<repo>/`.

## Pre objave — obavezno potvrditi sa ordinacijom
- Radno vreme (trenutno: pon–pet 09–19, sub 09–14) — u HTML-u i u JSON-LD `openingHoursSpecification`.
- Brojevi u sekciji „Ordinacija u brojevima" (20+, 6.000+, 10, 1.200+) — trenutno su pretpostavka.
- Fotografije: `images/ordinacija-1.jpg` … `ordinacija-6.jpg` su niske rezolucije; zameniti kvalitetnijim istim imenima.
- Sekcija „Rezultati": placeholderi za pre/posle snimke — dodati samo uz saglasnost pacijenata.
- Open Graph `og:image` i `url` postaviti na konačni domen kada bude poznat.

Kontakt podaci u kodu: Kneza Miloša 13, 36210 Vrnjačka Banja · tel: +38136611753.
