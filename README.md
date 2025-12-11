# NPAT Energy Patch

Patch do biblioteki [NPAT](https://github.com/jtmorrell/npat) dodający szczegółowe informacje o energii wiązki na wejściu i wyjściu z każdej folii w eksperymencie stacked-target.

## Nowe funkcjonalności

Po zastosowaniu patcha, każda folia w `Ziegler.stack` zawiera dodatkowe pola:

| Pole | Opis |
|------|------|
| `Ein_mu` | Średnia energia wiązki **wchodzącej** do folii [MeV] |
| `Eout_mu` | Średnia energia wiązki **wychodzącej** z folii [MeV] |
| `Ein_p05`, `Ein_p50`, `Ein_p95` | Percentyle (5%, 50%, 95%) rozkładu energii wejściowej |
| `Eout_p05`, `Eout_p50`, `Eout_p95` | Percentyle rozkładu energii wyjściowej |
| `flux_in` | Znormalizowany histogram energii na wejściu |
| `flux_out` | Znormalizowany histogram energii na wyjściu |

### Interpretacja fizyczna

- **`Ein_mu - Eout_mu`** — średnia strata energii w folii
- **Rozpiętość percentyli** (np. `Ein_p95 - Ein_p05`) — miara energy straggling
- **`Ein_p50` / `Eout_p50`** — mediana, bardziej odporna na wartości odstające niż średnia

## Instalacja

1. Znajdź lokalizację zainstalowanej biblioteki NPAT:
   ```bash
   python -c "import npat; print(npat.__file__)"
   ```
   Wynik będzie wyglądał np. tak:
   ```
   /home/user/.venv/lib/python3.12/site-packages/npat/__init__.py
   ```

2. Skopiuj plik `irradiation.py` z tego repozytorium do katalogu `npat/`:
   ```bash
   cp irradiation.py /ścieżka/do/site-packages/npat/
   ```

3. Gotowe! Nowe pola będą dostępne automatycznie.

## Przykład użycia

```python
from npat import Ziegler

# Definicja stacka (lub wczytanie z CSV)
stack = [
    {'name': 'Al_degrader', 'compound': 'Al', 'thickness': 0.5},
    {'name': 'SiO2_sample', 'compound': 'SiO2', 'thickness': 1.0, 'density': 2.65},
    {'name': 'Cu_monitor', 'compound': 'Cu', 'thickness': 0.025},
]

# Symulacja
zg = Ziegler(stack, E0=30.0, dE0=0.3, N=50000)

# Dostęp do nowych danych
for foil in zg.stack:
    if foil['name']:
        print(f"{foil['name']}:")
        print(f"  Ein:  {foil['Ein_mu']:.2f} MeV  (90% w zakresie {foil['Ein_p05']:.2f}–{foil['Ein_p95']:.2f})")
        print(f"  Eout: {foil['Eout_mu']:.2f} MeV  (90% w zakresie {foil['Eout_p05']:.2f}–{foil['Eout_p95']:.2f})")
        print(f"  ΔE:   {foil['Ein_mu'] - foil['Eout_mu']:.2f} MeV")
        print()
```

## Kompatybilność

- Testowane z NPAT w wersji instalowanej przez `pip install npat`
- Python 3.8+
- Oryginalne funkcjonalności (`mu_E`, `sig_E`, `flux`, `plot()`, `saveas()`) działają bez zmian

## Uwagi

- Patch **nie modyfikuje** oryginalnych pól `mu_E` i `sig_E` (opisują całą trajektorię w folii)
- Przy aktualizacji NPAT przez `pip` patch zostanie nadpisany — należy go ponownie zastosować

## Licencja

Oryginalna biblioteka NPAT jest udostępniona na licencji MIT (Copyright (c) 2018 The Python Packaging Authority).

Ten patch jest również udostępniony na licencji MIT — możesz go swobodnie używać, modyfikować i dystrybuować, pod warunkiem zachowania informacji o licencji.
