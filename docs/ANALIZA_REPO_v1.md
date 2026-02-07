# Analiza repozytorium AM-NASA v6

**Data:** 2026-02-07 | **Wersja projektu:** 0.1.0 | **Autor analizy:** Claude Code

---

## 1. Podsumowanie projektu

**AM-NASA v6** to astronomiczny silnik kalendarzowy napisany w Pythonie, laczacy autorski system czasu **AM (Anno Mundi)** z oficjalnymi efemerydami NASA/JPL. Projekt pelni role portfolio inzynierskiego, demonstrujac:

- Konwersje miedzy 13 systemami kalendarzowymi
- Walidacje na danych NASA/GSFC (zaemienia, supernowe, kometa Halleya)
- Integracje z efemerydami JPL (DE430/DE442 przez Skyfield)
- Pipeline danych CSV z pelnym ETL
- HTTP API (FastAPI) z interaktywnym UI

---

## 2. Architektura

```
                    FastAPI (app/main.py)
                         |
                    api.py (wrapper)
                    /    |    \
    konwersja_         ephemeris_     eclipses.py
    wielosystemowa.py  nasa.py       (widocznosc)
         |               |               |
         +-------+-------+-------+-------+
                 |
            am_core.py
         AM_EPOCH_JD = 1721670.0
                 |
         +-------+-------+
         |               |
    faza_ksiezyca.py  planetary_positions.py
    (fazy Ksiezyca)   (pozycje Slonca/Ksiezyca)
```

### Warstwy systemu

| Warstwa | Pliki | Odpowiedzialnosc |
|---------|-------|-----------------|
| **Rdzen (Core)** | `am_core.py`, `astro_sync.py` | Deterministyczna konwersja AM <-> JD |
| **Kalendarze** | `konwersja_wielosystemowa.py`, `kalendarze_lunisolarne.py` | 13 systemow kalendarzowych |
| **Astronomia** | `ephemeris_nasa.py`, `planetary_positions.py`, `faza_ksiezyca.py` | Efemerydy JPL, pozycje cial niebieskich |
| **Zacmienia** | `eclipses.py` | Widocznosc zacmien Slonca i Ksiezyca |
| **Geo/czas** | `geo_time.py`, `astro_timeframes.py` | Strefy czasowe, czas lokalny |
| **Walidacja** | `astro_validate.py` | Porownanie z danymi NASA |
| **Raporty** | `epoch_report.py` | Generacja CSV/HTML |
| **API** | `api.py`, `app/main.py` | HTTP endpoints + UI |
| **Pipeline danych** | `scripts/*.py` | ETL, walidacja, indeksowanie |

---

## 3. Stos technologiczny

| Kategoria | Technologia | Wersja |
|-----------|-------------|--------|
| Jezyk | Python | 3.10-3.12 |
| Framework HTTP | FastAPI | >=0.115 |
| Serwer ASGI | uvicorn | >=0.30 |
| Obliczenia numeryczne | NumPy | >=1.26 |
| Dane tabelaryczne | Pandas | >=2.0 |
| Astronomia | Skyfield | >=1.49 |
| Efemerydy JPL | jplephem | >=2.21 |
| Testy | pytest | >=8.0 |
| Licencja | MIT | - |

---

## 4. Funkcjonalnosc szczegolowa

### 4.1. Konwersja AM <-> JD (rdzen)

```python
AM_EPOCH_JD = 1721670.0
am = jd - AM_EPOCH_JD    # JD -> AM
jd = am + AM_EPOCH_JD    # AM -> JD
```

- **Deterministyczna**: ten sam input = ten sam output
- **Odwracalna**: roundtrip JD -> AM -> JD z pelna precyzja
- **Zwalidowana**: max delta < 1 dzien (historyczne), < 0.3 sek (wspolczesne)

### 4.2. Obslugiwane systemy kalendarzowe (13)

| System | Typ | Implementacja |
|--------|-----|---------------|
| Gregorian | Sloneczny | Fliegel-Van Flandern |
| Julian | Sloneczny | Fliegel-Van Flandern (bez korekty gregorianskeij) |
| AUC (Ab Urbe Condita) | Sloneczny | Przesuniety julianski |
| Hebrew | Lunisolarny | Algorytm Dershowitza-Reingolda |
| Islamic | Ksiezycowy | Tabularyczny (30-letni cykl) |
| Persian | Sloneczny | Algorytm Jalali |
| Chinese | Lunisolarny | Przyblizone epoki |
| Hindu | Lunisolarny | System Saka |
| Coptic | Sloneczny | Epoka Diokletyanska |
| Ethiopian | Sloneczny | Wzorowany na koptyjskim |
| French Revolutionary | Sloneczny | Epoka Republikanska |
| Maya | Chronologiczny | Long Count |
| AM (Anno Mundi) | Liniowy | Offset wzgledem JD |

### 4.3. API HTTP (FastAPI)

| Endpoint | Metoda | Funkcja |
|----------|--------|---------|
| `/` | GET | Interaktywny dashboard HTML/JS |
| `/convert` | GET | Data cywilna -> JD + AM + faza Ksiezyca |
| `/from-jd` | GET | JD -> AM + data + astronomia |
| `/events` | GET | Filtrowanie indeksu zdarzen (kind, status, limit) |
| `/events/{key}` | GET | Szczegoly pojedynczego zdarzenia |

**Przykladowa odpowiedz `/convert`:**
```json
{
  "input": {"system": "gregorian", "year": 2025, "month": 10, "day": 9},
  "time": {"JD": 2460596.5, "AM": 738926.5},
  "moon": {"phase_name": "pelnia", "illumination": 0.97},
  "geometry": {"elongation_deg": 172.3, "sun_ecliptic_lon_deg": 195.8}
}
```

### 4.4. Pipeline danych AMJD

```
Dane NASA/GSFC ----+
                   |
Dane RAW ----------+---> amjd_validate_master.py ---+
                   |                                 |
Dane wulkaniczne --+---> amjd_volcano_process.py ----+---> amjd_event_index.py
                   |                                 |         |
                   +---> amjd_raw_to_master_like.py -+    EVENT_INDEX.csv
                                                     |         |
                                        amjd_portfolio_summary.py
                                               |
                                      PORTFOLIO_SUMMARY.csv
```

**Zestawy danych (15 plikow CSV):**

| Plik | Rekordy | Rola |
|------|---------|------|
| AMJD_MASTER_GSFC_BATCH6 | ~20 | Kotwice referencyjne NASA |
| AMJD_VALIDACJA_GSFC_v1 | ~14 | Precyzyjne dane walidacyjne |
| AMJD_VALIDACJA_MASTER_AM_validated | 28 | Wyniki walidacji AM vs NASA |
| AMJD_RAW_DATA | wiele | Surowe dane z roznych zrodal |
| AMJD_VOLCANO_PROCESSED | 14 | Przetworzone erupcje wulkanow |
| AMJD_TOPO_VISIBILITY_SOLAR | setki | Siatka widocznosci zacmien slonca |
| AMJD_TOPO_VISIBILITY_LUNAR | setki | Siatka widocznosci zacmien ksiezyca |
| AMJD_EVENT_INDEX | ~40+ | Centralny indeks wszystkich zdarzen |
| AMJD_PORTFOLIO_SUMMARY | - | Statystyki zbiorcze |

### 4.5. Wyniki walidacji

- **28 rekordow** porownanych z danymi NASA/GSFC
- **status_AM**: OK=21, WARN=2, NA=5
- **max delta AM**: ~3.3e-06 dnia (~0.3 sekundy)
- **max delta JD**: 1.0 dzien (daty historyczne)
- **Kryterium**: >= 90% PASS przy progu |deltaJD| <= 1.0 d

---

## 5. Testy

**Stan: 9/9 PASSED** (zweryfikowane 2026-02-07)

| Test | Modul | Co sprawdza |
|------|-------|-------------|
| `test_epoch_zero` | am_core | AM=0 -> JD=1721670 |
| `test_roundtrip_simple` | am_core | JD -> AM -> JD (wspolczesne daty) |
| `test_pre_epoch_roundtrip` | am_core | Roundtrip dla dat historycznych |
| `test_epoch_constant_difference` | am_core | Srednia roznica = const |
| `test_sync_am_to_jd` | astro_sync | Synchronizacja AM -> JD |
| `test_sync_jd_to_am` | astro_sync | Synchronizacja JD -> AM |
| `test_gregorian` | full_pipeline | Konwersja gregorianска |
| `test_all_systems_basic` | full_pipeline | Wszystkie 11+ systemow |
| `test_full_pipeline_validation_and_reports` | full_pipeline | Pipeline + raporty CSV/HTML |

---

## 6. Mocne strony projektu

1. **Czysta separacja warstw** - rdzen (am_core) jest niezalezny od astronomii i API
2. **Determinizm** - czyste funkcje bez efektow ubocznych w rdzeniu
3. **Walidacja na danych NASA** - nie "wiara", lecz liczby (cytat z Bialej Ksiegi)
4. **Szeroka obsluga kalendarzy** - 13 systemow, w tym lunisolarne
5. **Kompletna dokumentacja** - Biala Ksiega, Errata, Raport, README (po polsku)
6. **Pipeline danych** - od surowych CSV do zwalidowanego indeksu
7. **Testy jednostkowe i integracyjne** - 100% pass rate
8. **Interaktywne API** - dashboard HTML z 3 formularzami

---

## 7. Obszary do rozwoju

### 7.1. Infrastruktura

| Priorytet | Obszar | Opis |
|-----------|--------|------|
| **Wysoki** | CI/CD | Brak GitHub Actions - dodac workflow pytest + lint |
| **Wysoki** | Docker | Brak Dockerfile - konteneryzacja ulatwi deployment |
| **Sredni** | Type hints | Brak Pydantic models - dodac walidacje wejscia API |
| **Sredni** | Pre-commit hooks | Brak automatycznego formatowania (black/ruff) |

### 7.2. Kod i architektura

| Priorytet | Obszar | Opis |
|-----------|--------|------|
| **Wysoki** | Pydantic models | Zastapic dict[str, Any] typowanymi modelami w API |
| **Wysoki** | Error handling | Rozszerzyc obsluge bledow w API (dedykowane kody) |
| **Sredni** | Cache Event Index | Zaladowanie CSV raz przy starcie serwera, nie per-request |
| **Sredni** | Async ephemeris | Asyncio dla ladowania efemeryd (dlugie I/O) |
| **Niski** | Database | Opcjonalne SQLite/PostgreSQL zamiast CSV dla duzych danych |

### 7.3. Funkcjonalnosc

| Priorytet | Obszar | Opis |
|-----------|--------|------|
| **Wysoki** | Wiecej kotwic GSFC | Rozbudowa MASTER z 20 do 50+ rekordow |
| **Wysoki** | Wizualizacje | Wykresy delta_JD/delta_AM (matplotlib/plotly) |
| **Sredni** | Nowe kalendarze | Kalendarz jabanczarski, babilonski, inne starozytne |
| **Sredni** | Batch API | Endpoint do konwersji wielu dat naraz |
| **Niski** | WebSocket | Real-time aktualizacje pozycji cial niebieskich |
| **Niski** | CLI tool | `am-nasa convert --system gregorian --date 2025-10-09` |

### 7.4. Jakosc i dokumentacja

| Priorytet | Obszar | Opis |
|-----------|--------|------|
| **Wysoki** | Pokrycie testow | Testy dla eclipses.py, geo_time.py, kalendarzy lunisolarnych |
| **Sredni** | API docs | Automatyczna dokumentacja OpenAPI/Swagger |
| **Sredni** | Benchmarki | Pomiar wydajnosci konwersji i ladowania efemeryd |
| **Niski** | i18n | Angielska wersja dokumentacji |

---

## 8. Proponowany plan rozwoju (roadmap)

### Faza 1: Stabilizacja (v0.2)
- [ ] Dodanie GitHub Actions (pytest + lint na push/PR)
- [ ] Dockerfile + docker-compose
- [ ] Pydantic models dla API input/output
- [ ] Cache AMJD_EVENT_INDEX.csv w pamieci serwera
- [ ] Rozszerzenie testow (eclipses, kalendarze lunisolarne)

### Faza 2: Rozbudowa danych (v0.3)
- [ ] Rozszerzenie MASTER GSFC do 50+ kotwic
- [ ] Wizualizacje w Jupyter (wykresy delta, timeline)
- [ ] Batch conversion endpoint
- [ ] Eksport wynikow do JSON/Parquet
- [ ] Integracja z NASA Horizons API (online)

### Faza 3: Produkcja (v0.4+)
- [ ] Deploy na cloud (Railway/Render/GCP)
- [ ] Monitoring i metryki (Prometheus/Grafana)
- [ ] Rate limiting i API keys
- [ ] CLI tool (`am-nasa` command)
- [ ] Angielska dokumentacja + landing page

---

## 9. Statystyki repozytorium

| Metryka | Wartosc |
|---------|---------|
| Commity | 8 |
| Moduly Python (core) | 14 |
| Skrypty CLI | 6 |
| Pliki danych CSV | 15 |
| Pliki testow | 4 (9 test cases) |
| Dokumentacja (md) | 5 plikow |
| Laczny rozmiar kodu (core) | ~60 KB |
| Rozmiar danych CSV | ~100 KB |
| Efemerydy JPL | Git LFS (duze pliki binarne) |
| Okres rozwoju | ~5 tygodni (XI-XII 2025) |
| Autor | Mateusz (bmateuszideas) |
| Licencja | MIT |

---

## 10. Wnioski

AM-NASA v6 to solidny projekt portfolio demonstrujacy:

1. **Kompetencje inzynierskie** - czysta architektura, testy, API, pipeline danych
2. **Kompetencje naukowe** - walidacja na danych NASA, algorytmy astronomiczne
3. **Kompetencje analityczne** - ETL, statystyki, raportowanie

Projekt jest w fazie **wczesnego MVP (v0.1)** z pelnym rdzeniem funkcjonalnym. Glowne kierunki rozwoju to: infrastruktura CI/CD, rozszerzenie pokrycia testami, wizualizacje danych, oraz konteneryzacja pod deployment.

---

*Raport wygenerowany automatycznie na podstawie analizy kodu zrodlowego, dokumentacji i historii git.*
