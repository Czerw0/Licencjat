# Licencjat

Cykliczność emocji oraz polaryzacja afektywna i językowa w komentarzach z politycznych subredditów
w czterech cyklach wyborów prezydenckich w USA (2012, 2016, 2020, 2024).

Pipeline prowadzi od surowych komentarzy z archiwum Arctic Shift do wyników czterech hipotez:

| | Hipoteza | Folder |
|---|---|---|
| H1 | w trakcie kampanii więcej emocji negatywnych niż przed nią | `h1_h3/` |
| H2 | w trakcie kampanii więcej emocji o wysokim pobudzeniu | `h1_h3/` |
| H3 | po kampanii emocje negatywne wracają do poziomu bazowego | `h1_h3/` |
| H4a | polaryzacja afektywna (WPA) wyższa w cyklach 2020–2024 niż 2012–2016 | `h4a/` |
| H4b | polaryzacja językowa (trafność klasyfikacji obozów) wyższa w 2020–2024 niż 2012–2016 | `h4b/` |

## Struktura repozytorium

Każdy notebook leży dokładnie jeden poziom pod katalogiem repozytorium, a numer w nazwie to kolejność uruchamiania w folderze.

### Foldery, które są w repozytorium

| Folder | Zawartość |
|---|---|
| `src/` | kod wspólny dla notebooków: `config.py` (subreddity, okna czasowe, fazy, modele, tematy, style wykresów), `cleaning.py` (czyszczenie jednego pliku), `weeks.py` (przypisanie do tygodnia i fazy), `terms.py` (wzmianki i maskowanie terminów obozów), `nli.py` (prawdopodobieństwa modelu NLI) |
| `scripts/` | `download_subreddit.py` – pobieranie komentarzy z API Arctic Shift do `data/` |
| `eda/` | eksploracja danych przed modelami: skan surowych plików (`01`), EDA surowych danych (`02`), dane po czyszczeniu (`03`), próba tygodniowa (`04`) oraz przegląd wszystkich hipotez przed analizą statystyczną (`05_hypotheses_summary`) |
| `cleaning/` | wybór kont botów (`01_bots`) i czyszczenie wszystkich 30 plików (`02_cleaning_all`) |
| `features/` | próba tygodniowa (`01_sample`), klasyfikacja emocji i sentymentu (`02_emotions`), agregacja tygodniowa i fazowa (`03_weekly_emotions`) |
| `h1_h3/` | emocje (H1–H3): walidacja modelu emocji (`01`), reguła niepewnej neutralności – odrzucona (`02`), dostrajanie modelu emocji – odrzucone (`03_finetune_emotions_colab`), EDA emocji (`04`), sondaże 538 i ocena prezydenta (`05`), emocje a sondaże (`06`), analizy H1–H3 (`07`–`09`) i analiza statystyczna (`10`–`12`, na razie szkielety) |
| `h4a/` | polaryzacja afektywna: słownik obozów (`01`), wzmianki (`02`), dostrajanie modelu NLI (`03_finetune_stance_colab`), nastawienie wobec obozu (`04_stance_colab`), WPA (`05`) i analiza statystyczna (`06`, szkielet) |
| `h4b/` | polaryzacja językowa: klasyfikator obozów (`01`), tematy BERTopic – dopasowanie modelu (`02_topics_fit_colab`), tematy we wszystkich fazach i w czasie (`03_topics_phases_colab`), profil tematów: top 10 cykli, emocje, WPA i słowa H4b w tematach (`04`), analiza statystyczna (`05`, szkielet) |
| `charts/` | notebooki generujące rysunki do pracy; rysunki trafiają do `charts/figures/` |
| `labels/` | ręczne etykiety (tylko `id`, termin i etykieta): `stance_train.csv`, `stance_test.csv` (nastawienie), `emotion_labels.csv` (400) i `emotion_test.csv` (200, zbiór testowy) (emocje) |
| `validation/` | zbiory komentarzy do ręcznego etykietowania (`id`, tekst) i pliki `_strata`: `emotion_to_label.csv` i `emotion_test_to_label.csv` (emocje), `stance_train_to_label.csv` i `stance_test_to_label.csv` (nastawienie wobec obozu) |

### Foldery, które istnieją tylko lokalnie (poza gitem)

| Folder | Dlaczego go nie ma w repozytorium |
|---|---|
| `data/` | surowe pliki `.jsonl` z Arctic Shift. GitHub ma limit 100 MB na plik, a pliki są dużo większe. Folder tworzy `scripts/download_subreddit.py` |
| `processed/` | wyniki pośrednie (parquety, tabele, modele) – duże i w całości odtwarzalne notebookami, więc ignorowane przez `.gitignore`. Tabele wynikowe są w `processed/results/` (`RESULTS_DIR`), w podfolderach: `h1/`, `h2/`, `h3/`, `h4a/`, `h4b/`, `topics/`, `terms/` (słowa obozów), `polls/` (emocje a sondaże), `validation/` (walidacja modeli). Poza tym m.in. `processed/polls/` (sondaże w tygodniach), `processed/topics/` (model BERTopic i tematy komentarzy), `processed/h4a/` (wzmianki, nastawienie, dostrojony model NLI) |
| `git_exclude/` | prywatne notatki robocze |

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

Cały folder repozytorium leży na Dysku Google w `MyDrive/Licencjat`, w tej samej strukturze folderów co lokalnie.
Pierwsza komórka wersji `_colab` montuje Dysk, przechodzi do folderu notebooka i doinstalowuje brakujące biblioteki.
Wyniki skopiuj z powrotem do lokalnego `processed/`.

| Notebook | Potrzebuje na Dysku (oprócz `src/` i samego notebooka) | Zapisuje |
|---|---|---|
| `features/02_emotions` (lokalnie z GPU albo w Colabie) | `processed/sample.parquet` | `processed/emotions/`, `processed/sentiment/` |
| `h1_h3/03_finetune_emotions_colab` | `labels/`, `validation/*_strata.csv`, `processed/sample.parquet` | `processed/results/validation/emotions_finetune/` |
| `h4a/03_finetune_stance_colab` | `labels/`, `processed/h4a/mentions.parquet` | `processed/h4a/nli_finetuned/`, `processed/results/validation/stance/` |
| `h4a/04_stance_colab` | `processed/h4a/mentions.parquet`, `processed/h4a/nli_finetuned/` | `processed/h4a/stance_*.parquet` |
| `h4b/02_topics_fit_colab` | `processed/sample.parquet` | `processed/topics/` (model, przypisania), `processed/results/topics/` |
| `h4b/03_topics_phases_colab` | `processed/sample.parquet`, `processed/topics/` | `processed/topics/topics_all_phases.parquet`, `processed/results/topics/` |

## Kolejność uruchamiania

L – lokalnie, C – Google Colab z GPU (lub lokalnie, jeśli jest karta).
Kroki w tej samej grupie, które nie zależą od siebie, można uruchamiać w dowolnej kolejności.

| # | Notebook / skrypt | Gdzie | Co robi | Zapisuje | Wymaga |
|---|---|---|---|---|---|
| 0 | `scripts/download_subreddit.py` | L | pobranie komentarzy z API | `data/*.jsonl` | – |
| 1.1 | `eda/01_raw_scan` | L | skan surowych plików: rekordy, daty, schemat, autorzy | `processed/phases.csv`, `processed/scan/` | 0 |
| 1.2 | `eda/02_raw_eda` | L | liczebności, braki i długości w surowych danych | `processed/eda/raw_*.csv` | 1.1 |
| 1.3 | `cleaning/01_bots` | L | wybór kont botów (lista znanych botów i przegląd najaktywniejszych kont) | `processed/bot_candidates.csv`, `processed/bots_grid/` | 1.1 |
| – | ręcznie | – | lista botów w `src/config.py` (`BOT_ACCOUNTS`) | – | 1.3 |
| 1.4 | `cleaning/02_cleaning_all` | L (kilkanaście godzin) | czyszczenie 30 plików; pomija pliki, które już istnieją | `processed/clean/`, `weekly_counts/`, `funnel/` | 0, lista botów |
| 1.5 | `eda/03_clean_eda` | L | wykonalność, lejek, długość tekstów po czyszczeniu | `processed/eda/*.csv` | 1.4 |
| 2.1 | `features/01_sample` | L | losuje do `MAX_PER_WEEK` komentarzy na subreddit i tydzień | `processed/sample.parquet` | 1.4 |
| 2.2 | `eda/04_sample_eda` | L | liczebność i długość próby | `processed/eda/` | 2.1 |
| 2.3 | `features/02_emotions` | C (GPU) | emocje (7 prawdopodobieństw) i sentyment (3 klasy) | `processed/emotions/`, `processed/sentiment/` | 2.1 |
| 2.4 | `features/03_weekly_emotions` | L | agregacja tygodniowa i fazowa | `weekly_emotions.csv`, `phase_emotions*.csv` | 2.3 |
| 3.1 | `h1_h3/01_validation_emotions` (sekcje 2 i 2a) | L | eksport 400 komentarzy do etykietowania i 200 nowych do zbioru testowego (zrobione raz – nie uruchamiać ponownie, nadpisuje `validation/`) | `validation/emotion_*` | 2.1 |
| – | ręcznie | – | etykietowanie, zapis `labels/emotion_labels.csv` i `labels/emotion_test.csv` | `labels/` | 3.1 |
| 3.2 | `h1_h3/01_validation_emotions` (sekcje 3–5) | L | trafność, κ, F1, macierz pomyłek, wariant bez `neutral`, korelacja z sentymentem | `processed/results/validation/{emotions,emotions_no_neutral,sentiment}/` | 2.4, etykiety |
| 3.3 | `h1_h3/02_uncertain_neutral` | L | reguła „niepewnej neutralności” (odrzucona) i błąd modelu w fazach na 600 etykietach | `processed/results/validation/emotions_uncertain_neutral/` | 2.3, etykiety |
| 3.4 | `h1_h3/03_finetune_emotions_colab` | C (GPU) | dostrajanie modelu emocji: walidacja krzyżowa, krzywa uczenia, ocena na zbiorze testowym (odrzucone – patrz niżej) | `processed/results/validation/emotions_finetune/` | etykiety |
| 3.5 | `h1_h3/04_emotions_eda` | L | emocje i usunięte komentarze w czasie i w fazach, wariant bez neutralności, sezonowość w subredditach odniesienia | `processed/eda/` | 2.4 |
| 3.6 | `h1_h3/05_polls` | L (wymaga internetu) | średnie sondażowe 538 i ocena prezydenta (Gallup); notowania z perspektywy obozu: własny kandydat, przeciwnik, różnica | `processed/polls/` | – |
| 3.7 | `h1_h3/06_polls_emotions` | L | korelacje emocji obozu z notowaniami (poziomy i zmiany z tygodnia na tydzień, każdy cykl osobno) | `processed/results/polls/` | 2.4, 3.6 |
| 3.8 | `h1_h3/07_h1_analysis`, `08_h2_analysis`, `09_h3_analysis` | L | tabele H1–H3; w H1 i H3 także analiza dodatkowa bez neutralności | `processed/results/h1/`, `h2/`, `h3/` | 2.4 |
| 4.1 | `h4a/01_camp_terms` | L | liczba komentarzy z każdym terminem obozu | `processed/results/terms/` | 2.1 |
| 4.2 | `h4a/02_mentions` | L | komentarze wspominające dokładnie jeden obóz | `processed/h4a/mentions.parquet` | 2.1 |
| – | ręcznie | – | etykiety nastawienia: `validation/stance_*_to_label.csv` → `labels/stance_train.csv`, `labels/stance_test.csv` | `labels/` | 4.2 |
| 4.3 | `h4a/03_finetune_stance_colab` | C (GPU) | dostrajanie modelu NLI: punkt odniesienia (model bez dostrajania), walidacja krzyżowa, trening końcowy, ocena na zbiorze testowym | `processed/h4a/nli_finetuned/`, `processed/results/validation/stance/` | etykiety |
| 4.4 | `h4a/04_stance_colab` | C (GPU) | `p_entail`, `critical` dla wzmianek (model dostrojony) | `processed/h4a/stance_*.parquet` | 4.2, 4.3 |
| 4.5 | `h4a/05_h4a_analysis` | L | WPA, porównanie 2020 + 2024 z 2012 + 2016 | `processed/results/h4a/` | 4.4 |
| 5.1 | `h4b/01_h4b_analysis` | L (długi, `n_jobs=-1`) | TF-IDF + regresja logistyczna, 100 powtórzeń × 4 cykle, słowa wyróżniające | `processed/results/h4b/` | 2.1 |
| 5.2 | `h4b/02_topics_fit_colab` | C (GPU) | dopasowanie BERTopic na próbie H4b (fazy szczytowa i przejściowa), zapis modelu | `processed/topics/`, `processed/results/topics/` | 2.1 |
| 5.3 | `h4b/03_topics_phases_colab` | C (GPU) | tematy dla wszystkich komentarzy politycznych ze wszystkich faz, udziały w fazach i tygodniach, słowa tematów | `processed/topics/`, `processed/results/topics/` | 5.2 |
| 5.4 | `h4b/04_topics_profile` | L | top 10 tematów w cyklach, emocje i WPA w tematach, słowa H4b w tematach | `processed/results/topics/` | 2.3, 4.4, 5.1, 5.3 |
| 6.1 | `eda/05_hypotheses_summary` | L | przegląd H1–H4b, walidacji i tematów przed analizą statystyczną | `processed/eda/` | 3.2, 3.8, 4.5, 5.1, 5.2 |
| 6.2 | `charts/01_cycle_design` | L | schemat cyklu i fazy | `charts/figures/` | – |
| 6.3 | `charts/02_eda_figures` | L | rysunki EDA | `charts/figures/` | 1.2, 1.4 |
| 6.4 | `charts/03_emotions_figures` | L | rysunki emocji | `charts/figures/` | 2.4, 3.8 |
| 6.5 | `charts/04_polarization_figures` | L | rysunki polaryzacji | `charts/figures/` | 4.5, 5.1 |
| 6.6 | `charts/05_polls_figures` | L | emocje obozów na tle przewagi kandydata w sondażach, notowania własne i przeciwnika, aprobata prezydenta (tło) | `charts/figures/` | 2.4, 3.6 |
| 6.7 | `charts/06_topics_figures` | L | top 10 tematów, mapy tematów (emocje, WPA), tematy w fazach i tygodniach, słowa H4b na tle tematów | `charts/figures/` | 5.4 |
| 7 | `h1_h3/10_h1_statistics` … `12_h3_statistics`, `h4a/06_h4a_statistics`, `h4b/05_h4b_statistics` | L | analiza statystyczna – szkielety, uruchamiać po wyborze testów | – | odpowiednia analiza |

Wyniki H1–H3 zostają w osobnych podfolderach `processed/results/h1/`, `h2/`, `h3/`, choć notebooki leżą we wspólnym folderze `h1_h3/`.

## Co sprawdzono i odrzucono

Pipeline zawiera także próby, które nie dały lepszego wyniku. Zostały w repozytorium, żeby każdą decyzję dało się prześledzić.

| Co sprawdzono | Wynik | Decyzja | Gdzie |
|---|---|---|---|
| Walidacja ręczna modelu emocji (400 komentarzy z cykli 2016 i 2024) | trafność 0,478 przy 0,468 dla „zawsze neutral”, κ = 0,26, F1 makro 0,33; przyjęte kryterium (trafność ≥ 60%) niespełnione | model zostaje (dostrajanie nie pomogło), wynik opisany jako ograniczenie; wariant bez neutralności jako analiza dodatkowa | `h1_h3/01_validation_emotions` |
| Dostrajanie modelu emocji na 400 własnych etykietach | walidacja krzyżowa κ = 0,33; zbiór testowy 200: κ = 0,225 wobec 0,223 bez dostrajania | odrzucone – H1–H3 liczone modelem bez dostrajania | `h1_h3/03_finetune_emotions_colab` |
| Reguła „niepewnej neutralności” (zerowanie `neutral`, gdy wygrywa z najmocniejszą emocją o mniej niż δ) | κ się nie poprawia; około połowę objętych komentarzy ręcznie oznaczono jako neutralne; błąd rośnie bardziej w fazach kampanii niż w bazowej | odrzucone (δ = 0) | `h1_h3/02_uncertain_neutral` |
| Model NLI bez dostrajania (zero-shot) do H4a | zbiór roboczy 97 komentarzy: BART κ = 0,17, DeBERTa κ = 0,48; test na 400 nowych komentarzach: κ = 0,12, F1 = 0,62 (tyle co „zawsze krytyka”), model wskazywał krytykę w 79% komentarzy, etykiety w 45% | odrzucony; model dostrojony na 480 etykietach, ocena na 200 odłożonych: κ = 0,59 | `h4a/03_finetune_stance_colab` (punkt odniesienia: model bez dostrajania na obecnych zbiorach) |
| Fuzzy C-Means do polaryzacji językowej (H4b) | klastry mogą odtwarzać podział na tematy zamiast na obozy | zastąpione klasyfikatorem nadzorowanym (TF-IDF + regresja logistyczna) | `h4b/01_h4b_analysis` |
| Inne klasyfikatory w H4b (naiwny Bayes, SVM, las losowy, gradient boosting) | ten sam kierunek różnicy między cyklami | regresja logistyczna jako jedyny model | – |
| Maskowanie słów meta (np. „mods”, „banned”) w H4b | trafność zmienia się najwyżej o 0,002 | analiza główna bez maskowania słów meta | `h4b/01_h4b_analysis`, sekcja 9 |
| Próg liczby komentarzy na konto (200) jako kryterium bota | wycinał głównie aktywnych ludzi (2–50% komentarzy zależnie od pliku) | bez progu; boty usuwane według listy 17 kont | `cleaning/01_bots` |
| Poparcie partii w wyborach do Kongresu (generic ballot, 538) | dane tylko dla cykli 2020 i 2024 | usunięte; jedynym źródłem sondaży są średnie 538 wyścigu prezydenckiego | – |
| Ponowne dopasowanie BERTopic z zapisem modelu | te same tematy i liczebności co w pierwszym dopasowaniu | model zapisany i użyty do przypisania tematów we wszystkich fazach | `h4b/02_topics_fit_colab` |

## Dane zewnętrzne (kontekst)

`h1_h3/05_polls` pobiera dane przy każdym uruchomieniu; adresy są w `src/config.py`.
Poziomów sondaży nie porównuje się między cyklami (metoda 538 zmieniała się między cyklami); związek emocji z sondażami liczy się osobno w każdym cyklu.

| Dane | Źródło | Zakres | Użycie |
|---|---|---|---|
| średnie sondażowe wyścigu prezydenckiego (krajowe, dzienne) | FiveThirtyEight (ABC News), repozytorium `fivethirtyeight/data`, folder `polls/`, licencja CC BY 4.0 | 2012 i 2016: od marca roku wyborów do dnia wyborów | analiza i rysunki |
| j.w. | plik `presidential_general_averages.csv` FiveThirtyEight – kopia w Internet Archive z 6.03.2025 (serwis zamknięto w marcu 2025) | 2020 i 2024: od końca lutego / marca roku wyborów do dnia wyborów | analiza i rysunki |
| aprobata urzędującego prezydenta | Gallup, zestawienie The American Presidency Project (UC Santa Barbara), strony „Public Approval” prezydentów | całe okna cykli | tylko rysunek tła, bez obliczeń |

Średnie 538 są krajowe, więc dotyczą głosów oddanych w całym kraju (popular vote), a nie Kolegium Elektorów, które rozstrzyga wybory.
W 2024 r. linia demokratów to do 21.07 Joe Biden, a od 24.07 Kamala Harris (`POLL_CANDIDATES`). Kandydaci spoza dwóch partii (Gary Johnson, Robert F. Kennedy Jr.)
są pominięci, więc poparcie obu kandydatów nie sumuje się do 100%.
