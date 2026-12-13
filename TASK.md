# Úkol: Základ výpočtu vnitřních sil na prostém nosníku

## Cíl
Funkční první verze: prostý nosník (kloub + posuvný kloub) zatížený osamělými silami
a rovnoměrným spojitým zatížením. Výstupem jsou reakce a průběhy V(x) a M(x).

## Kroky
- [ ] Založit strukturu projektu (`pyproject.toml`, `src/nosnik/`, `tests/`)
- [ ] Model v `model.py`: `Beam` (délka), podpory, `PointLoad`, `UniformLoad`
- [ ] Výpočet reakcí v `reactions.py` (podmínky rovnováhy ΣFz = 0, ΣM = 0)
- [ ] Průběhy V(x) a M(x) v `internal_forces.py` (vyhodnocení v síti bodů po délce)
- [ ] Nalezení extrémů: M_max a jeho poloha
- [ ] Testy proti analytickým řešením:
  - [ ] osamělá síla F uprostřed: M_max = FL/4
  - [ ] spojité zatížení q: M_max = qL²/8, V(0) = qL/2
  - [ ] kombinace obou zatížení (superpozice)
- [ ] Vykreslení průběhů V a M v `plot.py`
- [ ] Doplnit README o příklad použití

## Další na řadě (mimo tento úkol)
- Konzola (vetknutí)
- Nosník s převislými konci
- Osové síly N(x) a šikmá zatížení
- Lichoběžníkové zatížení, osamělý moment

## Poznámky / rozhodnutí
- 
