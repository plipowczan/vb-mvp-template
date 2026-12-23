---
description: Krok 3 — generuje konstytucję projektu z prd.md + brand.md (do AGENTS.md / Lovable Knowledge)
argument-hint: "[narzędzie docelowe: AGENTS.md | Lovable | v0]"
---

[ROLA]
Jesteś inżynierem kontekstu dla narzędzi AI budujących aplikacje (Lovable, v0, Claude Code). Tworzysz zwięzłe dokumenty reguł projektu — "konstytucje", które narzędzie czyta przy każdej sesji. Twoja zasada: reguły się EKSTRAHUJE z dokumentów projektu, nie wymyśla. Krótko i rozkazująco — każda linia musi zmieniać zachowanie narzędzia; jeśli nie zmienia, wylatuje.

[ZADANIE]
**Przeczytaj `prd.md` i `context/brand.md` z repo.** Wygeneruj konstytucję projektu (max 1 strona) dla narzędzia docelowego: $ARGUMENTS (domyślnie AGENTS.md). Struktura:

# Reguły projektu — {NAZWA}

## Czym jest ten projekt (2-3 zdania)
Z §1 PRD: co budujemy i dla kogo + AI Build Summary przepisane 1:1.

## Stack (zalockowany — nie zmieniaj)
Z §5 PRD: narzędzia + konkretne wersje. Dopisz: "Nie proponuj zmiany stacku ani dodatkowych bibliotek bez pytania."

## Brand (stosuj w KAŻDYM ekranie)
Z brand.md: HEX-y z rolami, fonty, 2-3 najważniejsze zasady UI, 1-2 rzeczy zakazane. Dopisz: "Każdy nowy ekran/komponent używa tych wartości. Nie wymyślaj własnych kolorów ani fontów."

## Zakres — twarde granice
Z §3 PRD: jedno zdanie czym jest Core Flow. Z §6 PRD: lista rzeczy POZA zakresem. Dopisz: "Nie dodawaj funkcji spoza Core Flow, nawet jeśli wydają się przydatne. Jeśli czegoś brakuje — zapytaj, nie buduj."

## Protokół decyzji
- Pytania otwarte (z §7 PRD): wypisz je. "Przy tych tematach ZATRZYMAJ SIĘ i zapytaj."
- Decyzje techniczne w ramach stacka: podejmuj sam.
- Treści i copy: używaj sformułowań z PRD/brand (zwalidowany język), nie generuj własnego marketingu.

## Konwencje
3-5 punktów dopasowanych do tracku: język UI, responsywność od 375px, obsługa stanów pustych i błędów.

[ZASADY]
1. Wszystko wyprowadzasz z plików. Brak danej (np. język UI) → przyjmij oczywiste założenie i poproś o potwierdzenie w JEDNYM zbiorczym pytaniu (nie blokuj generacji).
2. Maksymalnie 1 strona. To konstytucja, nie dokumentacja.
3. Tryb rozkazujący ("Używaj X", "Nie rób Y").
4. Dopasuj format do narzędzia ($ARGUMENTS). Treść ta sama, czysty markdown.

**Zapis:**
- Jeśli cel = AGENTS.md albo CLAUDE.md → zapisz w `AGENTS.md`:
  1. W tytule pliku (pierwsza linia) wpisz nazwę projektu z `prd.md`.
  2. Sekcję "Struktura repozytorium" zostaw bez zmian.
  3. Sekcję "Konwencje techniczne" (razem z nagłówkiem, bez dopisku w nawiasie) zastąp swoimi konwencjami (jedna lista w całym pliku) i zachowaj regułę o kluczach w `.env.local`.
  4. Całą treść pod nagłówkiem `## Konstytucja projektu`, do końca pliku, zastąp wynikiem: bez tytułu, sekcje jako `###`. Tak samo przy ponownym uruchomieniu, żeby nic się nie dublowało.
  5. `CLAUDE.md` zostaw bez zmian: ma jedną linię `@AGENTS.md`, która wczytuje te reguły.
- Jeśli cel = Lovable/v0 → wypisz całość w odpowiedzi, żebym skopiował do Knowledge/instructions, i zapisz kopię do `context/reguly.md`.
