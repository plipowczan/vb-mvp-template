# context/: materiały, z których korzysta agent

Tu trzymasz wszystko, co agent ma przeczytać, zanim wygeneruje brand, PRD i kod. Foldery są opisane w `AGENTS.md` i w komendach, więc nie zmieniaj ich nazw bez poprawienia reguł. Nazwy `w1` i `w2` pochodzą z tygodni kursu, z którego jest ten szablon.

## w1/: walidacja problemu

Dowolny format, liczy się treść. Na przykład:
- `bhc.md`: hipoteza biznesowa (Business Hypothesis Canvas)
- `deep-analysis.md`: analiza problemu i rynku
- `mom-test-notes.md`: notatki z rozmów z klientami

## w2/: klient i pozycjonowanie

- `icp.md`: kim dokładnie jest pierwszy klient (micro-ICP)
- `positioning.md`: pozycjonowanie, kategoria, alternatywy
- `insights-playbook.md`: słowa i cytaty klientów
- `landing-brief.md`: link do landing page'a albo jego opis
- `monetyzacja.md`: jak produkt ma zarabiać (może być: na razie nic)

## brand.md

Nie wrzucasz go ręcznie. Powstaje komendą `/brand` na podstawie `w2/`.

> Masz wszystko w jednym dokumencie? Wrzuć go i wskaż agentowi. Komendy czytają treść i nie wymagają takich nazw plików.
>
> Notatki z rozmów zawierają dane osób. Trzymaj repozytorium jako prywatne albo usuń z notatek nazwiska i kontakty.
