# Resolution-Aware Graph Clustering With Doppler-Consistent Temporal Recovery for Multi-Radar Automotive Tracking

Źródło: https://arxiv.org/abs/2612.08629
Data opracowania: 2026-12-18

> Uwaga: pełny tekst (arxiv.org, wersja HTML/PDF) był niedostępny z tego środowiska — domena arxiv.org jest zablokowana w ustawieniach sieci sesji. Opracowanie opiera się wyłącznie na abstrakcie/fragmentach z wyników wyszukiwania oraz na istniejącej krótkiej notatce. Liczby podano tylko te, które pojawiły się w tych źródłach.

## Abstract
Autorzy (Honglin He, Minti Liu) proponują front-end bez uczenia do klastrowania rzadkich odbić radaru samochodowego: promień sąsiedztwa dobierany jest osobno dla każdego odbicia na podstawie lokalnej rozdzielczości i rozstawu punktów, a krawędzie grafu zostają tylko wtedy, gdy są wzajemne i zgodne dopplerowsko. Izolowane ruchome odbicia są odzyskiwane z kilku poprzednich skanów, a w konfiguracji wieloradarowej etap wspólnego zegara grupuje pomiary asynchroniczne i fuzjonuje je w postaci informacyjnej. Ewaluacja na RadarScenes i MAN TruckScenes pokazuje mniejsze zanieczyszczenie klastrów tłem niż przy stałym promieniu.

## Problem
Standardowe klastrowanie gęstościowe (np. DBSCAN) używa globalnego, stałego promienia. Przy rzadkich chmurach radarowych powoduje to, że dalekie obiekty (gdzie rozdzielczość kątowa przekłada się na duże odległości między punktami) rozpadają się na fragmenty, a odbicia ruchome bywają sklejane z nieruchomym clutterem. Dodatkowo próg minimalnego rozmiaru klastra wycina obiekty dające tylko jedno odbicie. W układach wieloradarowych dochodzi problem asynchronicznych pomiarów z różnych czujników.

## Metoda
- **Adaptacyjny promień per odbicie** — skala sąsiedztwa jest funkcją lokalnej rozdzielczości czujnika i lokalnej gęstości/rozstawu punktów, a nie globalnym hiperparametrem.
- **Krawędzie wzajemne i zgodne dopplerowsko** — połączenie powstaje tylko, gdy oba punkty mieszczą się nawzajem w swoich sąsiedztwach i mają spójną prędkość radialną; ogranicza to sklejanie obiektów ruchomych z tłem.
- **Odzysk czasowy** — izolowane ruchome odbicia, które normalnie odpadłyby jako szum, są odzyskiwane na podstawie kilku ostatnich skanów.
- **Etap wspólnego zegara (multi-radar)** — zgodne pomiary asynchroniczne z różnych radarów są grupowane, a każda grupa fuzjonowana w postaci informacyjnej (information form).
Całość nie wymaga treningu; nowością jest powiązanie skali klastrowania z geometrią pomiaru oraz wbudowanie spójności Dopplera i historii skanów w konstrukcję grafu.

## Wyniki
- Względem przeszukania stałego promienia z tymi samymi regułami Dopplera i odzysku, adaptacyjny promień zmniejsza zanieczyszczenie tłem o **47%** przy porównywalnym poziomie odzysku.
- Ewaluacja na **28 oficjalnych sekwencjach walidacyjnych RadarScenes** przeciw **sześciu baseline'om** dostrojonym na danych treningowych.
- Na **MAN TruckScenes** metoda przewyższa DBSCAN przy jego najlepszym testowanym promieniu, po aktualizacji jedynie skal zależnych od czujnika.
- Ograniczenie wskazane przez autorów: odzysk (recovery) nadal ustępuje wariantowi ze stałym promieniem przy tych samych regułach.
Szczegółowych tabel i pozostałych metryk (np. wyników śledzenia) nie udało się zweryfikować bez pełnego tekstu.

## Wnioski
Praca pokazuje, że w rzadkich, niejednorodnie próbkowanych danych radarowych parametr skali klastrowania warto wyprowadzać z lokalnej geometrii pomiaru zamiast szukać go siatką. Podejście jest lekkie, interpretowalne i bez uczenia, więc nadaje się jako front-end dla klasycznych trackerów w systemach wbudowanych oraz łatwo przenosi się między zestawami czujników (TruckScenes wymagał tylko zmiany skal sensorowych). Kompromis: mniej zanieczyszczeń kosztem nieco niższego odzysku, co ma znaczenie przy obiektach o pojedynczych odbiciach. Brak porównania (w dostępnych fragmentach) z metodami uczonymi end-to-end i niezweryfikowany wpływ na końcowe metryki śledzenia ograniczają ocenę — warto sprawdzić pełny tekst przed zastosowaniem.
