# Reguły projektu: {NAZWA PROJEKTU}

> Ten plik agent czyta w każdej sesji. Ma dwie warstwy:
> 1. **Struktura repozytorium** (poniżej, zostaw ją: mówi, gdzie co leży)
> 2. **Konstytucja projektu** (na dole, powstaje komendą `/reguly` z `prd.md` i `context/brand.md`)
>
> To jedyne miejsce na reguły. `CLAUDE.md` tylko wczytuje ten plik.

## Struktura repozytorium (gdzie szukać kontekstu)

- `context/w1/`: walidacja problemu (hipoteza biznesowa, analiza, notatki z rozmów z klientami)
- `context/w2/`: klient i pozycjonowanie (micro-ICP, positioning, cytaty z rozmów, landing page, model zarabiania)
- `context/brand.md`: brand reference (HEX-y, fonty, voice & tone). Stosuj w KAŻDYM ekranie.
- `prd.md`: żywy dokument. CO budujemy, JEDEN Core Flow (§3). Wracasz do niego przy każdej decyzji.
- `goals.md`: milestone'y M1–M5 i log decyzji.

Gdy budujesz UI, czytaj `context/brand.md` i stosuj wartości stamtąd. Gdy decydujesz o zakresie, czytaj `prd.md` §3 (Core Flow) i §6 (Out of scope). Nie buduj nic spoza Core Flow.

## Konwencje techniczne (domyślne, nadpisze je `/reguly`)

- Język UI: {polski / angielski, ustal}
- Responsywność: od 375px wzwyż
- Każdy widok z danymi: obsłuż stan pusty i stan błędu
- Nie proponuj zmiany stacku ani nowych bibliotek bez pytania
- Klucze i hasła wyłącznie w `.env.local`, nigdy w kodzie ani w plikach `.md`

---

<!-- KONSTYTUCJA PROJEKTU: wynik komendy /reguly trafia pod nagłówek poniżej -->

## Konstytucja projektu

_(pusto: uruchom `/reguly`. Trafi tutaj zamrożony stack, brand, granice zakresu i protokół decyzji)_
