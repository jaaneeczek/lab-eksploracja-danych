# SRS – System oceny jakości czerwonego wina

Autor: Jan Domański

Wersja: 1.1 (poprawiona po recenzji koleżeńskiej)


## 1. Cel dokumentu

Dokument opisuje wymagania systemu, który na podstawie wyników badań chemicznych czerwonego wina przewiduje, czy wino zostanie dobrze ocenione. Dokument powstaje po to, żeby przed dalszą rozbudową projektu z Lab 5–7 było jasno spisane, co system ma robić i po czym poznamy, że działa poprawnie. Jest przeznaczony dla działu kontroli jakości winiarni (odbiorca biznesowy), dla zespołu danych, który buduje i utrzymuje model, oraz dla osób, które będą system testować.


## 2. Opis ogólny systemu

System wczytuje plik z wynikami badań laboratoryjnych win (11 cech chemicznych, np. kwasowość, cukier resztkowy, siarczyny, pH, zawartość alkoholu) i dla każdego wina przewiduje, czy będzie ono dobre (ocena 6 lub wyższa w skali 0–10), czy słabsze (ocena 3–5). Wynik pomaga działowi kontroli jakości wcześniej wyłapać partie, które mogą zostać słabo ocenione, zanim trafią do degustacji.

Użytkownicy:

- pracownik działu kontroli jakości, który wczytuje wyniki badań i odczytuje predykcje,
- analityk danych, który trenuje model, porównuje wersje i sprawdza raporty driftu.

Dane: zbiór Red Wine Quality, 1599 win i 12 kolumn (11 cech liczbowych i ocena jakości), źródło: https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009 (oryginalnie UCI Machine Learning Repository, Cortez i in., 2009).

Model: regresja logistyczna, która w Lab 7 miała najlepsze accuracy (0,7406) i jest zarejestrowana w MLflow jako NajlepszyModelLab07.

Ograniczenia i założenia:

- Zbiór nie zawiera danych osobowych, każdy wiersz opisuje wino, a nie osobę, więc RODO nie ma tu zastosowania.
- Zbiór pochodzi z UCI Machine Learning Repository, gdzie zbiory są udostępniane na licencji CC BY 4.0, więc przy użyciu trzeba wskazać autorów.
- Dane dotyczą tylko czerwonego wina portugalskiego vinho verde, więc model nie powinien oceniać innych win.
- Plik z danymi nie jest przechowywany w repozytorium, jest tylko link do zbioru.
- W pliku jest 240 zduplikowanych wierszy, a wiersze nie są wymieszane losowo (raport Evidently w Lab 7 wykrył drift między pierwszą a drugą połową pliku).


## 3. Wymagania funkcjonalne

| ID | Wymaganie | Priorytet |
|----|-----------|-----------|
| WF-01 | System powinien wczytać plik CSV z wynikami badań, który ma 11 kolumn z cechami chemicznymi wina. | wysoki |
| WF-02 | System powinien wypisać liczbę braków w każdej kolumnie i liczbę zduplikowanych wierszy. | średni |
| WF-03 | System powinien przeskalować cechy StandardScalerem dopasowanym tylko do danych treningowych. | wysoki |
| WF-04 | System powinien wytrenować model klasyfikacji na 80% danych i policzyć accuracy oraz F1 na pozostałych 20%. | wysoki |
| WF-05 | System powinien zwrócić dla każdego wina predykcję (dobre albo słabsze) i prawdopodobieństwo, że wino jest dobre. | wysoki |
| WF-06 | System powinien zapisywać każdy trening w MLflow razem z parametrami, metrykami i plikiem modelu. | średni |
| WF-07 | System powinien rejestrować wybrany model w rejestrze modeli MLflow z numerem wersji. | średni |
| WF-08 | System powinien zapisywać każdą predykcję razem z datą i wersją modelu, który jej użył. | niski |
| WF-09 | System powinien generować raport driftu (Evidently), który porównuje dane referencyjne z aktualnymi dla każdej kolumny. | wysoki |


### 3.1 Kryteria akceptacji

| ID | Kryterium akceptacji |
|----|----------------------|
| WF-01 | Zakładając plik winequality-red.csv z 1599 wierszami, gdy użytkownik go wczyta, wtedy df.shape zwróci (1599, 12). |
| WF-04 | Zakładając podział 80/20 z random_state=42, gdy model zostanie wytrenowany, wtedy dla 320 win testowych zostaną wypisane accuracy i F1, a oba wyniki będą co najmniej 0,74 (WNF-05). |
| WF-09 | Zakładając podział danych na reference (799 wierszy) i current (800 wierszy), gdy zostanie uruchomiony raport DataDriftPreset, wtedy powstanie plik drift_report.html z testem i p-value dla każdej z 12 kolumn oraz informacją, czy cały zbiór ma drift. |

Wszystkie trzy kryteria da się sprawdzić w notatniku lab-07/lab07_mlops.ipynb: kształt danych wypisuje komórka df.shape, accuracy i F1 dla 320 win są w Kroku 2 i Zadaniu 2 (0,7406 i 0,7414), a raport driftu powstaje w Kroku 4.


### 3.2 Macierz śledzenia wymagań

| ID | Etap projektu | Gdzie zrealizowano | Status |
|----|---------------|--------------------|--------|
| WF-01 | dane | lab-05/lab05_eda.ipynb (Krok 2) | zrealizowane |
| WF-02 | dane | lab-05/lab05_eda.ipynb (Krok 3 i Zadanie 2) | zrealizowane |
| WF-03 | przygotowanie | lab-06/lab06_model.ipynb (Zadanie 3) | zrealizowane |
| WF-04 | model | lab-06/lab06_model.ipynb (Krok 3), lab-07/lab07_mlops.ipynb (Zadanie 2, F1) | zrealizowane |
| WF-05 | model | lab-06/lab06_model.ipynb (Krok 3, tylko predykcja) | częściowo, brak prawdopodobieństwa |
| WF-06 | model | lab-07/lab07_mlops.ipynb (Krok 2) | zrealizowane |
| WF-07 | model | lab-07/lab07_mlops.ipynb (Krok 3) | zrealizowane |
| WF-08 | monitoring | brak | nie zrealizowane |
| WF-09 | monitoring | lab-07/lab07_mlops.ipynb (Krok 4), lab-07/drift_report.html | zrealizowane |

Wymagania jeszcze niezrealizowane:

- WF-05: trzeba dodać model.predict_proba(X_test), żeby oprócz klasy zwracać prawdopodobieństwo, że wino jest dobre.
- WF-08: trzeba dopisać zapis predykcji do pliku albo tabeli z kolumnami: data, id wina, predykcja i wersja modelu z rejestru MLflow.


## 4. Wymagania niefunkcjonalne

| ID | Obszar | Wymaganie | Priorytet |
|----|--------|-----------|-----------|
| WNF-01 | wydajność | System powinien zwrócić predykcje dla pliku z 1599 winami w czasie poniżej 5 s w standardowej sesji Google Colab (CPU, bez GPU). | średni |
| WNF-02 | bezpieczeństwo | Repozytorium z kodem i modelem powinno być prywatne i dostępne tylko dla członków zespołu. | wysoki |
| WNF-03 | dostępność | System powinien być dostępny dla działu kontroli jakości 99% czasu w dni robocze w godzinach 8:00–16:00. | średni |
| WNF-04 | skalowalność | System powinien przetworzyć plik z 100 000 win bez zmian w kodzie w czasie poniżej 60 s. | niski |
| WNF-05 | jakość modelu | Model powinien mieć na zbiorze testowym accuracy i F1 (weighted) nie niższe niż 0,74, czyli nie niższe niż wynik z Lab 7 (0,7406 i 0,7414). | wysoki |
| WNF-06 | monitoring | Raport driftu powinien być generowany co tydzień, a gdy accuracy na nowych ocenionych winach spadnie o 5 pkt proc., model powinien zostać wytrenowany ponownie. | średni |
| WNF-07 | powtarzalność | Podział danych i trening powinny używać random_state=42, żeby po ponownym uruchomieniu notatnika metryki różniły się o mniej niż 0,001. | średni |
| WNF-08 | bezpieczeństwo | Każdy członek zespołu powinien logować się do GitHub z weryfikacją dwuetapową (2FA). | średni |


## 5. Wymagania środowiska analitycznego

| Obszar | Wymaganie | Szczegóły | Po co |
|--------|-----------|-----------|-------|
| Narzędzia | Google Colab, GitHub | Python 3, notatniki .ipynb, repozytorium lab-eksploracja-danych | praca bez instalacji i historia zmian |
| Biblioteki | pandas 3.0.5, numpy 2.5.3, scikit-learn 1.9.1, matplotlib 3.11.2, seaborn 0.13.2, joblib 1.6.0 | wersje z pip freeze | powtarzalność wyników |
| MLOps | mlflow 3.18.0, evidently 0.7.23 | wersje z pip freeze, dane MLflow w pliku mlflow.db | śledzenie eksperymentów i monitoring |
| Dane wejściowe | plik CSV | kodowanie UTF-8, separator przecinek, nagłówki w pierwszym wierszu, 12 kolumn liczbowych | poprawne wczytanie pliku |
| Sprzęt | standardowa sesja Google Colab | lokalnie co najmniej 8 GB RAM, plik ma około 100 KB | trening i raporty bez GPU |

Wersje bibliotek odczytałem poleceniem:

```
!pip freeze | grep -iE "pandas|numpy|scikit-learn|matplotlib|seaborn|joblib|mlflow|evidently"
```

Wynik:

```
evidently==0.7.23
joblib==1.6.0
matplotlib==3.11.2
mlflow==3.18.0
numpy==2.5.3
pandas==3.0.5
scikit-learn==1.9.1
seaborn==0.13.2
```

Uwaga: MLflow 3 wymaga przy zapisie drzewa decyzyjnego parametru serialization_format='cloudpickle', a Evidently 0.7 importuje się przez from evidently import Report. W starszych wersjach ten sam kod nie działa, dlatego wersje są podane dokładnie.
