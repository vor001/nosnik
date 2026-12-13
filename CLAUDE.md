# Projekt nosnik

Python knihovna pro výpočet vnitřních sil (N, V, M) na staticky určitých nosnících
(prostý nosník, konzola, nosník s převislými konci).

## Komunikace
- Odpovídej česky.
- Komentáře, docstringy a dokumentace česky; názvy v kódu (proměnné, funkce, třídy) anglicky.

## Příkazy
- Instalace (vývojová): `python -m pip install -e .[dev]`
- Testy: `python -m pytest`
- Lint: `python -m ruff check .`
- Formátování: `python -m ruff format .`

## Struktura
- `src/nosnik/model.py` – datové třídy: `Beam`, podpory, zatížení
- `src/nosnik/reactions.py` – výpočet reakcí z podmínek rovnováhy
- `src/nosnik/internal_forces.py` – průběhy N(x), V(x), M(x)
- `src/nosnik/plot.py` – vykreslení průběhů (matplotlib)
- `tests/` – testy pytest, struktura kopíruje `src/nosnik/`

## Konvence výpočtu
- Jednotky vždy SI: m, N, N/m, N·m. Žádné převody uvnitř výpočtu.
- Osa x vede zleva doprava, počátek v levém konci nosníku.
- Zatížení kladné směrem dolů (gravitačně).
- Znaménková konvence vnitřních sil:
  - N kladná = tah
  - V kladná, pokud otáčí elementem ve směru hodinových ručiček
  - M kladný, pokud táhne spodní vlákna
- Řešíme pouze staticky určité úlohy. Staticky neurčitou úlohu odmítni výjimkou, nepočítej ji.

## Pravidla pro kód
- Python 3.11+, typové anotace všude.
- Dataclasses pro model; výpočetní funkce bez vedlejších efektů.
- Závislosti: `numpy`, `matplotlib`; pro vývoj `pytest`, `ruff`. Další přidávej jen po domluvě.
- Každý nový výpočet musí mít test ověřený proti analytickému řešení
  (např. prostý nosník se spojitým zatížením: M_max = qL²/8).
- Porovnávání floatů v testech přes `pytest.approx`.

## Aktuální úkol
- Aktuální úkol je v TASK.md. Na začátku práce si ho přečti.
- Po dokončení kroku ho odškrtni a do sekce Poznámky zapiš důležitá rozhodnutí.

@TASK.md
