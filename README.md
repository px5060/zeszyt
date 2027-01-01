# ZESZYT — karty z zeszytu

Aplikacja (PWA) pod `https://px5060.github.io/zeszyt/`. Pokazuje kody tabeli **TRÓJKA (T50)** tak, jak w papierowym zeszycie:
karta = dwie połowy, każda połowa = 3 tercje (wiersze 1–10 · 11–20 · 21–28), czyli 6 tercji na karcie.
Karty od 0 jak w zeszycie: karta 0 (21–26), karta 1 (4 części), od karty 2 standard — szczegóły w `RULES.md`.
Kod w wierszu: `−` = 0, `+` = 1; pierwszy znak = pierwsza cyfra kodu, środkowy = środkowa, trzeci = ostatnia.
PIKOFF (T60) ma w zeszycie inny układ — na razie go nie ma.
Licznik setek kodów (Nr w tabeli TRÓJKA: 1 … 99, 00, 1 …) przy prawej krawędzi — od prawej połowy karty 60, jak w zeszycie.

- Kody czytane ze wspólnej pamięci telefonu (ten sam adres px5060.github.io), te same co w RAZEM / SZUKAJ / MOJE:
  baza `seed_t50.txt` z aplikacji MOJE (`/moje/…`) + kody dopisane w telefonie (`t50razem_v1_added`).
- ＋ Dopisz kod (− / +) → kod trafia do wszystkich aplikacji; „nr karty” + Idź → przejście do karty.
- Dotknięcie wiersza → mecz (skróty drużyn, np. PAO-RAD); Enter = następny wiersz. Przy wpisanym meczu: „⤒ Dodaj mecz przed” / „⤓ Dodaj mecz po” — wstawia pusty wiersz, dalsze mecze zjeżdżają o jeden w dół (1.38.0); „Usuń mecz” — podciąga je do góry. Własne dane ZESZYTU tylko pod kluczami `zeszyt_…`.
- Kartka zawsze w kolorach zeszytu (biała, niebieska kratka, czarny tusz, czerwone linie).
- Dwa palce: rozsuń — powiększenie, zsuń — z powrotem normalnie (1.39.6); przy powiększeniu jeden palec przesuwa obraz, karta się nie przewraca.
- Na górze pasek przycisków do pozostałych aplikacji (jak w MOJE) + ZESZYT.
- **Modele pod kartą w sekcjach jak w MOJE** (1.39.0): 🟧 GRAJ TERAZ (krok od 2. na następnym wierszu), 🟨 ZA CHWILĘ, 🟦 CZEKAJĄ (bez gry i modele na 1. kroku),
  🟥 PO LOST i 📊 MOJE MODELE (tabela kroków k1…k10: ✗ / T / H / C / LOST; 💰 zakład — kratka kroku w obwódce, 1.39.1; dotknięcie — Statystyki); każda sekcja zwijana. Dotknij modelu — jego wiersze na kartach, przytrzymaj — opis z zakładem, Statystykami i Prześledź (fioletowy start, czerwone kroki
  z numerami, zielony WIN, kolejne kroki do limitu w pomarańczowych ramkach) i opis, co się dzieje; można wybrać kilka modeli naraz —
  wspólny wiersz ma „×2”; w grze oznaczenia tylko do limitu (w Prześledź także kroki po limicie, szare, do „LOST”); „🔍 Prześledź” — wszystkie gry na całym zeszycie; zwinięta sekcja — oznaczenia jej modeli znikają.
  Modele dodaje się z SZUKAJ W ZESZYCIE („🔎 Dodaj model ▶” na dole); nazwa modelu ta sama w obu miejscach. Kwadracik żółty = czekaj, miga = graj (od 2. kroku).
  Model oceniony przez Claude ma znaczek **🔍 GRAĆ / OBSERWUJ / NIE GRAĆ**, w opisie — „Cała ocena” (tylko do odczytu; decyzja w MOJE → 🔍 OCENY).
- **🔎 SZUKAJ W ZESZYCIE** (`/zeszyt/modele/`, na pasku „🔎 SZUKAJ W Z”): wyszukiwarka modeli — sam ustawiasz: gramy na (X+X / +XX / XX+), start (po 1 / 2 pustych,
  od razu), warunek, grę do kroku, ile gier co najmniej i ile BUST najwyżej; stan: GRAJ teraz (krok w następnym wierszu), CZEKAJ na grę (kolejny krok za kilka wierszy),
  od 1. kroku (po pustej trójce) — na kafelku krok i za ile wierszy.
  „➕ Do zeszytu” — model trafia do listy modeli w ZESZYCIE. Silnik wspólny: `silnik.js`.

- **SZUKAJ W ZESZYCIE T60** (`/zeszyt/modele/t60.html`, przełącznik T50 / T60): strony 30 wierszy (3 × 10) albo tercje po 10, gra na 1xx/2xx/3xx, x1x, xx1,
  1–9 wierszy modelu, sprawdzenie na nowszej części tabeli, LOST, dopisywanie kodu T60.

- **ZESZYT T60** (`/zeszyt/t60.html`, przełącznik T50 / T60): strony 30 wierszy (3 × 10), kody cyframi, modele z SZUKAJ T60,
  zakłady, cofanie i dopisywanie kodu T60 — wszystko jak w ZESZYCIE T50.

Bez budowania — `index.html` jest gotowy. Ikony: `python3 make_icons.py`. Zasady pracy: `RULES.md`.

- **📐 Progresje od Claude** (1.35.0) — przytrzymaj kartę: pokaż / schowaj progresje ułożone przez Claude (`progresje.json` w repo kodów). Zasady: `RULES.md`. Od 1.36.0 także w ramce ZESZYTU w MOJE (statystyki modelu) — zapisuje się w ZESZYCIE.
