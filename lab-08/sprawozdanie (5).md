Lab 8

Jan Domański

Dokument SRS

Finalny dokument jest w pliku lab-08/srs.md. Opisuje mój projekt z Lab 5–7: system, który na podstawie wyników badań chemicznych czerwonego wina przewiduje, czy wino będzie dobrze ocenione (zbiór Red Wine Quality z Kaggle, regresja logistyczna z rejestru MLflow).

Dokument ma pięć sekcji: cel dokumentu, opis ogólny systemu, wymagania funkcjonalne (9 wymagań, WF-01 do WF-09), wymagania niefunkcjonalne (8 wymagań, WNF-01 do WNF-08, w tym wydajność, bezpieczeństwo, dostępność, skalowalność i jakość modelu) oraz wymagania środowiska analitycznego z wersjami bibliotek z pip freeze.


Uwagi z recenzji koleżeńskiej

Recenzent: [IMIĘ I NAZWISKO]

| Nr | Uwaga recenzenta | Co zmieniłem i dlaczego |
|---|---|---|
| 1 | Do WNF-02: w jednym zdaniu są dwa wymagania, prywatne repozytorium i logowanie z weryfikacją dwuetapową. Nie da się ich sprawdzić osobno. | Rozdzieliłem je. WNF-02 mówi teraz tylko o prywatnym repozytorium dostępnym dla członków zespołu, a logowanie z 2FA przeniosłem do nowego wymagania WNF-08. Zgodnie z zasadą, że jedno wymaganie opisuje jedną cechę. |
| 2 | Do WNF-01: czas poniżej 5 s nie mówi, na jakim sprzęcie. Na słabym komputerze i w Colab wynik może być inny, więc nie wiadomo, kiedy wymaganie jest spełnione. | Dopisałem, że czas dotyczy standardowej sesji Google Colab (CPU, bez GPU), bo w tym środowisku robiłem cały projekt i to samo środowisko jest opisane w sekcji 5. |

Po poprawkach zmieniłem wersję dokumentu z 1.0 na 1.1. Każdą poprawkę zatwierdziłem osobnym commitem z opisem, więc w historii repozytorium widać, co zmieniła recenzja.


Zadanie 1 - kryteria akceptacji

Wybrałem trzy wymagania funkcjonalne: WF-01 (wczytanie pliku), WF-04 (trening i ocena modelu) i WF-09 (raport driftu). Dla każdego zapisałem kryterium w formie „Zakładając…, gdy…, wtedy…” i dodałem je do SRS jako podsekcję 3.1. Wszystkie trzy da się sprawdzić w notatniku lab-07/lab07_mlops.ipynb: df.shape zwraca (1599, 12), accuracy i F1 dla 320 win testowych to 0,7406 i 0,7414, a w Kroku 4 powstaje drift_report.html z wynikiem dla każdej z 12 kolumn.

![Kryteria akceptacji](screenshots/zadanie1_kryteria_akceptacji.png)


Zadanie 2 - macierz śledzenia wymagań

Macierz jest w SRS jako podsekcja 3.2. Dla każdego wymagania funkcjonalnego wskazałem etap projektu (dane, przygotowanie, model albo monitoring) i notatnik z repozytorium, w którym zostało zrealizowane. Siedem wymagań jest zrealizowanych, WF-05 tylko częściowo, bo model zwraca klasę, ale nie prawdopodobieństwo (trzeba dodać predict_proba), a WF-08 nie jest zrealizowane wcale, bo predykcje nie są nigdzie zapisywane razem z datą i wersją modelu (trzeba dopisać zapis do pliku z wersją modelu z rejestru MLflow).

![Macierz śledzenia](screenshots/zadanie2_macierz_sledzenia.png)
