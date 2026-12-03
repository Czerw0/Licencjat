# Licencjat

Cykliczność emocji oraz polaryzacja afektywna i językowa w komentarzach z politycznych subredditów
w czterech cyklach wyborów prezydenckich w USA (2012, 2016, 2020, 2024).

Pipeline prowadzi od surowych komentarzy z archiwum Arctic Shift do wyników czterech hipotez:

| | Hipoteza | Folder |
|---|---|---|
| H1 | w trakcie kampanii więcej emocji negatywnych niż przed nią | `h1/` |
| H2 | w trakcie kampanii więcej emocji o wysokim pobudzeniu | `h2/` |
| H3 | po kampanii emocje negatywne wracają do poziomu bazowego | `h3/` |
| H4a | polaryzacja afektywna (WPA) wyższa w cyklach 2020–2024 niż 2012–2016 | `h4a/` |
| H4b | polaryzacja językowa (trafność klasyfikacji obozów) wyższa w 2020–2024 niż 2012–2016 | `h4b/` |

## Struktura repozytorium

### Foldery, które są w repozytorium

| Folder | Zawartość |
|---|---|
| `src/` | kod wspólny dla notebooków: `config.py` (subreddity, okna czasowe, fazy, modele, style wykresów), `cleaning.py` (czyszczenie jednego pliku), `weeks.py` (przypisanie do tygodnia), `terms.py` (słowniki obozów), `nli.py` (prawdopodobieństwa modelu NLI) |
| `scripts/` | `download_subreddit.py` – pobieranie komentarzy z API Arctic Shift do `data/` |
| `eda/` | eksploracja danych na kolejnych etapach: skan surowych plików (`01`), EDA surowych danych (`02`), po czyszczeniu (`03`), próby tygodniowej (`04`), emocji (`05`) oraz zestawienie wszystkich hipotez i tematów przed analizą statystyczną (`06`) |
| `cleaning/` | czyszczenie wszystkich 30 plików (`01_cleaning_all`) |
| `features/` | próba tygodniowa (`01_sample`), klasyfikacja emocji i sentymentu (`02_emotions`), agregacja tygodniowa i fazowa (`03_weekly_emotions`) |
| `extra/` | analizy pomocnicze: boty (`01`), słowa obozów (`02`), walidacja modelu emocji (`03`), walidacja modelu NLI bez dostrojenia (`04`, wersja `_colab`), dostrajanie modelu NLI (`05_finetune_stance_colab`), dostrajanie modelu emocji (`06_finetune_emotions_colab`, sprawdzone i nieużywane – patrz krok 4.5), reguła „niepewnej neutralności” i błąd modelu emocji w fazach (`07_uncertain_neutral`), średnie sondażowe, poparcie partii i ocena prezydenta (`08_polls`, dane kontekstowe) |
| `h1/` `h2/` `h3/` `h4a/` `h4b/` | po jednym folderze na hipotezę: `*_analysis` (tabele i wykresy robocze) oraz `*_statistics` (analiza statystyczna, na razie szkielety). W `h4a/` dodatkowo `h4a_mentions` i `h4a_stance_colab`, w `h4b/` dodatkowo `h4b_topics` i `h4b_topics_colab` (tematy, BERTopic) |
| `charts/` | notebooki generujące rysunki do pracy wyniki trafiają do `charts/figures/` |
| `labels/` | ręczne etykiety (tylko `id`, termin i etykieta): `stance_train.csv`, `stance_test.csv` (nastawienie), `emotion_labels.csv` (400) i `emotion_test.csv` (200, zbiór testowy) (emocje) |
| `validation/` | zbiory komentarzy do ręcznego etykietowania (`id`, tekst) i pliki `_strata`: `emotion_to_label.csv` i `emotion_test_to_label.csv` (emocje), `stance_train_to_label.csv` i `stance_test_to_label.csv` (nastawienie wobec obozu) |

### Foldery, które istnieją tylko lokalnie (poza gitem)

| Folder | Dlaczego go nie ma w repozytorium |
|---|---|
| `data/` | surowe pliki `.jsonl` z Arctic Shift. GitHub ma limit 100 MB na plik, a pliki są dużo większe. Folder tworzy `scripts/download_subreddit.py` przed pobraniem go nie ma |
| `processed/` | wyniki pośrednie (parquety, tabele, wyniki modeli) – duże i w całości odtwarzalne notebookami, więc ignorowane przez `.gitignore`. `RESULTS_DIR` (`processed/results/`) to miejsce na wszystkie tabele wynikowe, w podfolderach: `h1/`, `h2/`, `h3/`, `h4a/`, `h4b/`, `topics/`, `terms/` (słowa obozów), `validation/` (walidacja modeli). `processed/polls/` – średnie sondażowe, poparcie partii i ocena prezydenta w tygodniach (`extra/08_polls`) |
| `git_exclude/` | prywatne notatki robocze i archiwum starego kodu |

## Uruchamianie lokalnie

```
uv sync
```

Wymagany Python ≥ 3.13. Notebooki otwiera się z katalogu ich folderu (importy `from src...` zakładają, że katalog nadrzędny to katalog repozytorium).
`torch` jest instalowany z indeksu CUDA 12.8 (`pytorch-cu128`).

Surowe dane pobiera się skryptem:

```
python scripts/download_subreddit.py
```

## Uruchamianie w Google Colab

Cały folder repozytorium (razem z `data/` i `processed/`) leży na Dysku Google w `MyDrive/Licencjat`.
Pierwsza komórka wersji `_colab` montuje Dysk i przechodzi do folderu notebooka. Do Colaba wystarczą `src/`, `labels/`,
`processed/sample.parquet`, `processed/h4a/mentions.parquet` i sam notebook. Wyniki skopiuj z powrotem do lokalnego `processed/`.

## Kolejność uruchamiania

L – lokalnie, C – Google Colab z GPU (lub lokalnie, jeśli jest karta).
Kroki w tej samej grupie, które nie zależą od siebie, można uruchamiać w dowolnej kolejności.

| # | Notebook / skrypt | Gdzie | Co robi | Zapisuje | Wymaga |
|---|---|---|---|---|---|
| 0 | `scripts/download_subreddit.py` | L | pobranie komentarzy z API | `data/*.jsonl` | – |
| 1.1 | `eda/01_raw_scan` | L | skan surowych plików: rekordy, daty, schemat, autorzy | `processed/phases.csv`, `processed/scan/` | 0 |
| 1.2 | `eda/02_raw_eda` | L | liczebności, braki i długości w surowych danych | `processed/eda/raw_*.csv` | 1.1 |
| 1.3 | `extra/01_bots` | L | wybór kont botów i progu liczby komentarzy na konto | `processed/bot_candidates.csv`, `bots_review.csv` | 1.1 |
| – | ręcznie | – | lista botów i próg w `src/config.py` | – | 1.3 |
| 2.1 | `cleaning/01_cleaning_all` | L (kilka–kilkanaście godzin) | czyszczenie 30 plików pomija pliki, które już istnieją | `processed/clean/`, `weekly_counts/`, `funnel/` | 0, lista botów |
| 2.2 | `eda/03_clean_eda` | L | wykonalność, lejek, retencja po czyszczeniu | `processed/eda/*.csv` | 2.1 |
| 3.1 | `features/01_sample` | L | losuje do `MAX_PER_WEEK` komentarzy na subreddit i tydzień | `processed/sample.parquet` | 2.1 |
| 3.2 | `eda/04_sample_eda` | L | liczebność i długość próby | `processed/eda/` | 3.1 |
| 3.3 | `features/02_emotions` | C (GPU) | emocje (7 prawdopodobieństw) i sentyment (3 klasy) | `processed/emotions/`, `processed/sentiment/` | 3.1 |
| 3.4 | `features/03_weekly_emotions` | L | agregacja tygodniowa i fazowa | `weekly_emotions.csv`, `phase_emotions*.csv` | 3.3 |
| 3.5 | `eda/05_emotions_eda` | L | emocje i usunięte komentarze w czasie i fazach | `processed/eda/` | 3.4 |
| 4.1 | `extra/03_validation_emotions` (sekcja 2) | L | eksport 400 komentarzy do ręcznego etykietowania | `validation/` | 3.3 |
| 4.2 | ręcznie (`validation/emotion_to_label.csv`) | – | etykietowanie, zapis `labels/emotion_labels.csv` | `labels/` | 4.1 |
| 4.3 | `extra/03_validation_emotions` (sekcje 4–5) | L | F1, macierz pomyłek, walidacja bez `neutral` (4a), korelacja z sentymentem | `processed/results/validation/{emotions,emotions_no_neutral,sentiment}/` | 3.4, 4.2 |
| 4.4 | `extra/03_validation_emotions` (sekcja 2a) | L | eksport 200 nowych komentarzy – zbiór testowy do dostrajania | `validation/emotion_test_to_label*.csv` | 3.1 |
| 4.5 | `extra/06_finetune_emotions_colab` | C (GPU) | dostrajanie modelu emocji: punkt odniesienia, walidacja krzyżowa i krzywa uczenia na 400, trening końcowy, ocena na 200 testowych. Dostrojony model nie poprawił zgodności (κ 0,225 vs 0,223 bez dostrajania), więc nie jest używany – H1–H3 liczone modelem bez dostrajania | `processed/results/validation/emotions_finetune/` | 4.2, 4.4 |
| 4.6 | `extra/07_uncertain_neutral` | L | reguła „niepewnej neutralności” (nie stosowana) i błąd modelu emocji w fazach na 600 etykietach | `processed/results/validation/emotions_uncertain_neutral/` | 3.3, 4.2, 4.5 |
| 5.1 | `h1/h1_analysis` | L | tabele H1 | `processed/results/h1/h1_*.csv` | 3.4 |
| 5.2 | `h2/h2_analysis` | L | tabele H2 | `processed/results/h2/h2_*.csv` | 3.4 |
| 5.3 | `h3/h3_analysis` | L | tabele H3 | `processed/results/h3/h3_*.csv` | 3.4 |
| 6.1 | `extra/02_camp_terms` | L | liczba komentarzy z każdym terminem obozu | `processed/results/terms/camp_terms_*.csv` | 3.1 |
| 6.2 | `h4a/h4a_mentions` | L | komentarze wspominające dokładnie jeden obóz | `processed/h4a/mentions.parquet` | 3.1, 6.1 |
| 6.3 | `extra/05_finetune_stance_colab` | C (GPU) | dostrajanie modelu NLI: walidacja krzyżowa, trening końcowy, ocena na zbiorze testowym | `processed/h4a/nli_finetuned/`, `processed/results/validation/stance/` | `labels/stance_train.csv`, `labels/stance_test.csv` |
| 6.4 | `h4a/h4a_stance_colab` | C (GPU) | `p_entail`, `critical` dla wzmianek (dostrojonym modelem) | `processed/h4a/stance_*.parquet` | 6.2, 6.3 |
| 6.5 | `h4a/h4a_analysis` | L | WPA, porównanie 2020 + 2024 z 2012 + 2016 | `processed/results/h4a/h4a_*.csv` | 6.4 |
| 7.1 | `h4b/h4b_analysis` | L (długi, `n_jobs=-1`) | TF-IDF + regresja logistyczna, powtórzenia dla 4 cykli | `processed/results/h4b/h4b_*.csv` | 3.1 |
| 8 | `h4b/h4b_topics_colab` (opcjonalnie) | L lub C | tematy (BERTopic, eksploracyjnie) | `processed/results/topics/topics_*.csv` | 3.1 |
| 9.1 | `charts/01_cycle_design` | L | schemat cyklu i fazy | `charts/figures/` | – |
| 9.2 | `charts/02_eda_figures` | L | rysunki EDA | `charts/figures/` | 1.2, 2.1 |
| 9.3 | `charts/03_emotions_figures` | L | rysunki emocji | `charts/figures/` | 3.4, 5.3 |
| 9.4 | `charts/04_polarization_figures` | L | rysunki polaryzacji | `charts/figures/` | 6.5, 7.1 |
| 9.5 | `extra/08_polls` | L (wymaga internetu) | średnie sondażowe i poparcie partii (538) oraz ocena prezydenta (Gallup) w tygodniach | `processed/polls/` | – |
| 9.6 | `charts/05_polls_figures` | L | emocje obozów na tle średniej sondażowej, poparcia partii i oceny prezydenta | `charts/figures/` | 3.4, 9.5 |
| 9.7 | `eda/06_hypotheses_summary` | L | zestawienie H1–H4b, walidacji i tematów przed analizą statystyczną | – | 4.3, 5.1–5.3, 6.5, 7.1, 8 |
| 10 | `h1/h1_statistics` … `h4b/h4b_statistics` | L | analiza statystyczna – szkielety, uruchamiać po wyborze testów | – | odpowiednia analiza |

## Dane zewnętrzne (kontekst)

`extra/08_polls` pobiera dane przy każdym uruchomieniu; adresy są w `src/config.py`.

| Dane | Źródło | Zakres |
|---|---|---|
| średnie sondażowe wyścigu prezydenckiego (krajowe, dzienne) | FiveThirtyEight (ABC News), repozytorium `fivethirtyeight/data`, folder `polls/`, licencja CC BY 4.0 | 2012 i 2016: od marca roku wyborów do dnia wyborów |
| j.w. | plik `presidential_general_averages.csv` FiveThirtyEight – kopia w Internet Archive z 6.03.2025 (serwis zamknięto w marcu 2025) | 2020 i 2024: od końca lutego / marca roku wyborów do dnia wyborów |
| poparcie partii w wyborach do Kongresu (generic ballot, krajowe, dzienne) | plik `generic_ballot_averages.csv` FiveThirtyEight – kopia w Internet Archive z 6.03.2025 | 2020: 1.04.2019 – 2.11.2020, 2024: 1.04.2023 – 5.11.2024; dla 2012 i 2016 brak danych 538 |
| aprobata urzędującego prezydenta | Gallup, zestawienie The American Presidency Project (UC Santa Barbara), strony „Public Approval” prezydentów | całe okna cykli |

Średnie 538 są krajowe, więc dotyczą głosów oddanych w całym kraju (popular vote), a nie Kolegium Elektorów, które rozstrzyga wybory.
W 2024 r. linia demokratów to do 21.07 Joe Biden, a od 24.07 Kamala Harris (`POLL_CANDIDATES`). Kandydaci spoza dwóch partii (Gary Johnson, Robert F. Kennedy Jr.)
są pominięci, więc poparcie obu kandydatów nie sumuje się do 100%.
