# VB MVP Template: szablon startowy do budowy MVP z agentem AI

Szablon repozytorium do 7-dniowej budowy MVP. W środku jest struktura na Twój kontekst, reguły dla agenta i 4 komendy, które prowadzą od pozycjonowania do listy milestone'ów. Powstał na kurs Startup Builders #2 i jest używany w odcinkach 15 i 16 modułu MVP w Vibers Tribe.

Kod aplikacji powstaje tutaj. Opis całego procesu, prompty do wklejania i prezentacja są w osobnym repozytorium, żeby nie zaśmiecały kontekstu agenta: https://github.com/plipowczan/vb-w3-materials

## Która ścieżka jest Twoja

- **Ścieżka Tech** (w komendach: Track Tech; Claude Code albo inny agent kodujący): kopiujesz szablon, pracujesz w repozytorium i używasz komend `/brand`, `/prd`, `/reguly`, `/milestones`.
- **Ścieżka Builder** (w komendach: Track Builder; Lovable, v0, Bolt): bierzesz [prompty do wklejania](https://github.com/plipowczan/vb-w3-materials/tree/main/prompts) i pracujesz w swoim narzędziu. Ten szablon może Ci służyć jako miejsce na kontekst i log decyzji.

## Co musisz mieć przed startem

Szablon nie zastępuje rozmów z klientami. Komendy potrzebują informacji z dwóch wcześniejszych etapów:

| Folder | Etap | Co wrzucić |
|---|---|---|
| `context/w1/` | walidacja problemu | hipoteza biznesowa, analiza problemu, notatki z rozmów z klientami |
| `context/w2/` | klient i pozycjonowanie | kim jest klient, pozycjonowanie, cytaty z rozmów, link do landing page'a (jeśli jest), jak produkt ma zarabiać |

Nazwy `w1` i `w2` pochodzą z tygodni kursu i zostały, bo odwołują się do nich komendy. Liczy się treść, a nie nazwy plików: jeden dokument z całością też wystarczy. Jeśli czegoś brakuje, `/prd` dopyta, zamiast zgadywać.

## 1. Załóż repozytorium z szablonu (5 minut)

1. Kliknij **Use this template → Create a new repository** i nazwij je jak projekt, np. `clear-table-mvp`. Dostajesz czystą historię, bez powiązania z oryginałem.
2. Ustaw repozytorium jako **prywatne**. Trafią do niego notatki z rozmów z klientami.
3. Ścieżka Tech: sklonuj je na komputer. Ścieżka Builder: może zostać na GitHubie.
4. Wrzuć swoje materiały do `context/w1/` i `context/w2/`.
5. Ścieżka Tech: otwórz folder w Claude Code. Komendy działają od razu, bo leżą w `.claude/commands/`.

> **Inny agent niż Claude Code?** Komend z `.claude/commands/` nie zobaczy. Poproś go: „Przepisz pliki z `.claude/commands/` na skille (SKILL.md)” albo skorzystaj z promptów do wklejania.

## 2. Uruchom komendy po kolei

Każdy krok korzysta z wyniku poprzedniego.

| Krok | Komenda | Co powstaje | Z czego korzysta |
|---|---|---|---|
| 1 | `/brand` | `context/brand.md` | `context/w2/`, w razie potrzeby `context/w1/` |
| 2 | `/prd` | `prd.md` | `context/w1/`, `context/w2/`, `context/brand.md` |
| 3 | `/reguly` | reguły w `AGENTS.md` (dla Lovable i v0: tekst do wklejenia i kopia w `context/reguly.md`) | `prd.md`, `context/brand.md` |
| 4 | `/milestones` | `goals.md` | `prd.md` |

Słowa, które zobaczysz w wynikach:

- **Core Flow**: jedna ścieżka użytkownika od wejścia do efektu. W 7 dni budujesz tylko ją.
- **Micro-ICP**: wąsko opisany pierwszy klient.
- **DoD (Definition of Done)**: warunki, po których poznasz, że krok jest skończony. Każdy da się sprawdzić na „tak” albo „nie”.
- **Tura**: jeden krok agenta w Claude Code. Limit tur chroni przed pracą bez końca.
- **`/goal`**: polecenie Claude Code, które każe agentowi pracować aż do spełnienia warunku. Gotowe polecenia dostajesz w `goals.md` (ścieżka Tech). Wklejasz po jednym, w nowej sesji, i sprawdzasz wynik przed następnym.

Po każdym kroku przeczytaj wynik i popraw go, zanim pójdziesz dalej. Błąd w PRD wraca potem w każdym ekranie.

Przebieg całej budowy, od przygotowania do wdrożenia, opisuje [PLAYBOOK.md](https://github.com/plipowczan/vb-w3-materials/blob/main/PLAYBOOK.md).

## 3. Co gdzie leży

```
context/
├─ w1/          Twoje materiały: walidacja problemu
├─ w2/          Twoje materiały: klient i pozycjonowanie
└─ brand.md     powstaje z /brand
prd.md          powstaje z /prd
goals.md        powstaje z /milestones, plus log decyzji
AGENTS.md       reguły projektu, jedyne miejsce, w którym je zmieniasz
CLAUDE.md       jedna linia, która wczytuje AGENTS.md
README.md       ten plik; po wdrożeniu dopisz adres swojej aplikacji
```

Agent zna tę strukturę z `AGENTS.md`. Jeśli zmienisz nazwę folderu, popraw ją też tam i w komendach.

**Kluczy i haseł nie zapisuj w żadnym z tych plików.** Ich miejsce to `.env.local`, który jest już w `.gitignore`.

## 4. Skille zamiast komend (opcjonalnie, Claude Code)

Zamiast `/prd` możesz użyć pełniejszego skilla `/ss:prd`, a przy pracy nad milestone'ami skilla `/ss:prepare-goal`. Oba są w otwartym repozytorium [shared-skills](https://github.com/200iqlabs/shared-skills). W Claude Code wpisz po kolei:

```
/plugin marketplace add 200iqlabs/shared-skills
```

```
/plugin install ss@shared-skills
```

Potem uruchom Claude Code od nowa. To samo z terminala: `claude plugin marketplace add 200iqlabs/shared-skills`, a potem `claude plugin install ss@shared-skills`.

Komendy z tego szablonu działają bez instalowania czegokolwiek.

## 5. Log decyzji

Na końcu `goals.md` jest sekcja **Log decyzji**. Dopisuj jedną linię na sesję, np. „[2027-01-14] M3: flow bez koszyka, bo §3 ma jeden produkt”.

- Ścieżka Tech: poproś agenta „dopisz decyzje z tej sesji do goals.md”.
- Ścieżka Builder: Lovable nie zapisze tego z czatu, więc dopisuj ręcznie.

## Licencja

[MIT](./LICENSE). Możesz używać, zmieniać i rozwijać te materiały, także komercyjnie.
