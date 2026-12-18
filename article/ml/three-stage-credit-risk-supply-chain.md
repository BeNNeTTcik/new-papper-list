# A Three-Stage Progressive Credit Risk Assessment Framework for Supply Chain Finance Based on Three-Way Decision and Ensemble Learning

Źródło: https://doi.org/10.17559/tv-20251219003221
Data opracowania: 2026-12-18

> Uwaga: Pełny tekst artykułu nie był dostępny (doi.org oraz hrcak.srce.hr nie były osiągalne z tego środowiska). Opracowanie oparto wyłącznie na abstrakcie i fragmentach z wyników wyszukiwania (Tehnički vjesnik, wpis w repozytorium Hrčak). Szczegóły metody i konkretne liczby nie zostały zweryfikowane.

## Abstract
Autorzy proponują trzyetapowy, progresywny framework oceny ryzyka kredytowego w finansowaniu łańcucha dostaw (supply chain finance, SCF), łączący teorię decyzji trójwartościowej (three-way decision) z modelem zespołowym Multi Type Cascade Forest. Najpierw oddziela się próbki „pewne” od „niepewnych”, następnie niepewne ocenia się ponownie po ukierunkowanej augmentacji danych, a na końcu przedsiębiorstwa ryzykowne dzielone są na klasy niskiego, średniego i wysokiego ryzyka. Na danych małych i średnich firm produkcyjnych podejście poprawia czułość (recall) i F1 względem tradycyjnej, jednoetapowej klasyfikacji binarnej.

## Problem
Ocena zdolności kredytowej MŚP w łańcuchach dostaw cierpi na skąpość danych, silną nierównowagę klas (mało przypadków niewypłacalności) i zbyt gruboziarniste wyjście — typowe modele dają decyzję binarną „dobry/zły” w jednym przejściu. Taki schemat wymusza decyzję także dla próbek niejednoznacznych, co przy niezbalansowanych danych prowadzi do przeoczania firm ryzykownych (niska czułość) i nie daje kredytodawcy informacji o stopniu ryzyka.

## Metoda
- **Etap 1 – decyzja trójwartościowa z odroczeniem:** próbki dzielone są na regiony akceptacji, odrzucenia i decyzji odroczonej; przypadki pewne są klasyfikowane od razu, niepewne trafiają dalej.
- **Etap 2 – ukierunkowana augmentacja:** dla próbek niepewnych stosuje się strategie augmentacji danych dostarczające dodatkowej informacji, po czym następuje ich ponowna ocena. Augmentacja jest więc selektywna, a nie stosowana do całego zbioru.
- **Etap 3 – gradacja ryzyka:** model Multi Type Cascade Forest (wariant kaskadowego lasu w stylu deep forest, łączący różne typy drzew) dzieli próbki ryzykowne na trzy poziomy ryzyka.
Nowością jest połączenie mechanizmu odroczonej decyzji z selektywną augmentacją i wieloklasową gradacją w jednym, sekwencyjnym procesie. Dokładne progi, typy augmentacji i konfiguracja kaskady nie były widoczne w dostępnych źródłach.

## Wyniki
W dostępnych fragmentach nie podano konkretnych liczb. Główne ustalenie: na zbiorze małych i średnich przedsiębiorstw produkcyjnych framework osiąga wyższy recall i F1 niż tradycyjny jednoetapowy model binarny, a poprawa jest szczególnie widoczna przy identyfikacji firm wysokiego ryzyka. Nie udało się zweryfikować wielkości zbioru, listy baseline'ów ani testów istotności.

## Wnioski
Praca pokazuje sensowną alternatywę dla schematu „zrównoważ klasy i klasyfikuj”: wysiłek modelu (i augmentacja) koncentruje się na trudnych, niepewnych przypadkach, a wynik ma formę gradacji ryzyka użyteczną dla decyzji kredytowych (np. różnicowanie limitów czy zabezpieczeń). Ograniczenia, na ile da się ocenić z abstraktu: walidacja na jednym sektorze (produkcyjne MŚP), porównanie głównie z prostym jednoetapowym baseline'em binarnym, ryzyko, że augmentacja niepewnych próbek wprowadza syntetyczne artefakty, oraz większa złożoność i wrażliwość na progi decyzji trójwartościowej. Praktycznie podejście ma sens dla banków i platform SCF z małymi, niezbalansowanymi danymi, gdzie koszt przeoczenia firmy ryzykownej jest wysoki; przed wdrożeniem warto sprawdzić przenośność na inne branże i porównanie z silnymi baseline'ami (gradient boosting z kalibracją, cost-sensitive learning).
