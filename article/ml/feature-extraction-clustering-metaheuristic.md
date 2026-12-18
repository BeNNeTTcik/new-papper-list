# Feature Extraction-Based Model to Enhance Data Clustering Performance Using a Metaheuristic Algorithm

Źródło: https://doi.org/10.5815/ijisa.2026.06.04
Data opracowania: 2026-12-18

> Uwaga: nie udało się pobrać pełnego tekstu. Sieć tej sesji blokuje doi.org i stronę wydawcy (mecs-press.org), więc opracowanie powstało tylko na podstawie streszczenia ze strony wydawcy (dostępnego we fragmentach wyników wyszukiwania) i wcześniejszej krótkiej notatki w repozytorium. Szczegółów, tabel ani zbiorów danych nie dało się sprawdzić. Bibliografia: IJISA, t. 18, nr 6, s. 52-62, autorzy Shailendra Singh Yadav i Kamal Sutaria, data publikacji 8.12.2026.

## Abstract
Autorzy dodają etap ekstrakcji cech przed klastrowaniem metaheurystycznym. Grey Wolf Optimizer (GWO) szuka centroidów na zredukowanej, lepiej dobranej reprezentacji danych, a nie na surowych, wysokowymiarowych atrybutach. Do wyboru zestawu cech służy ręcznie zaprojektowana (handcrafted) metodyka ekstrakcji. Według autorów dodanie tego etapu wyraźnie poprawia jakość klastrów, ich stabilność i odporność.

## Problem
Metaheurystyki takie jak GWO czy PSO często służą do klastrowania jako alternatywa dla k-means, bo słabiej grzęzną w minimach lokalnych. Zwykle jednak działają na pełnej przestrzeni cech. W danych wysokowymiarowych cechy redundantne i zaszumione zacierają strukturę klastrów, a przestrzeń poszukiwań centroidów staje się większa i trudniejsza. W efekcie spada jakość podziału i jego powtarzalność między uruchomieniami. Prace z tej dziedziny skupiają się głównie na ulepszaniu samego optymalizatora, a o reprezentację wejścia dbają rzadziej.

## Metoda
- Etap 1: ekstrakcja i wybór cech metodą handcrafted, czyli bez uczenia reprezentacji. Usuwa redundancję i zmniejsza wymiar danych. Streszczenie nie podaje, z jakich transformacji się składa.
- Etap 2: klastrowanie GWO. Każdy osobnik populacji koduje zestaw centroidów, a funkcja celu mierzy zwartość klastrów. Według wcześniejszej notatki chodzi o kryterium typu SSE.
- Ocena: metryki wewnętrzne, czyli SSE oraz odległości wewnątrz- i międzyklastrowe, oraz wskaźniki Rand Index i Dunn Index. Oba wskaźniki pojawiają się w słowach kluczowych artykułu. Obliczenia prowadzono na standardowych zbiorach benchmarkowych, a punktem odniesienia jest PSO.
- Nowość polega raczej na połączeniu znanych elementów (preprocessing cech i GWO) niż na nowym algorytmie.

## Wyniki
Liczb z tabel nie widziałem. Według wcześniejszej notatki, opartej na streszczeniu, poprawa jakości klastrów względem klastrowania na surowych danych wynosi około 15%. Nie udało się sprawdzić, której metryki i których zbiorów ta liczba dotyczy. Jakościowo autorzy twierdzą, że wariant z ekstrakcją cech daje lepsze, stabilniejsze i bardziej odporne klastry niż wariant bez niej oraz niż porównywany PSO. Nie wiadomo, na ilu zbiorach testowano metodę ani czy podano rozrzut wyników między uruchomieniami lub testy statystyczne.

## Wnioski
Główny wniosek jest praktyczny: w klastrowaniu metaheurystycznym lepsza reprezentacja wejścia może dać więcej niż zmiana optymalizatora. To intuicyjne i spójne z literaturą. Ograniczenia, które widać już po streszczeniu:
- ekstrakcja cech jest ręczna, więc przenoszenie jej na nowe domeny wymaga pracy;
- jako baseline podano tylko PSO, bez k-means++ i bez prostych redukcji wymiaru, takich jak PCA i UMAP z k-means;
- wynik około 15% bez kontekstu metryki trudno ocenić;
- czasopismo jest niszowe.

Podejście ma sens tam, gdzie i tak używa się metaheurystyk do klastrowania danych tabelarycznych średniej wymiarowości i można tanio dodać krok preprocessingu. Zanim się je przyjmie, warto je porównać z PCA połączonym z k-means. Badaczom szukającym nowego algorytmu raczej się nie przyda.
