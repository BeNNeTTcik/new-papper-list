# Effect of Training Data Size on Clustering Quality and Runtime: K-Means versus Mini-Batch K-Means on Retail Transactions

Źródło: https://doi.org/10.69533/informatech.volume3number2.767
Data opracowania: 2026-12-18

> Uwaga: Pełny tekst artykułu był niedostępny (domena doi.org zablokowana w środowisku, wyszukiwarka nie zwróciła strony wydawcy ani PDF). Opracowanie opiera się wyłącznie na krótkim opisie/abstrakcie artykułu; podane liczby pochodzą z tego opisu, a szczegółowe wyniki liczbowe (czasy, wartości metryk) nie były dostępne.

## Abstract
Autorzy przeprowadzili kontrolowane porównanie klasycznego K-Means i Mini-Batch K-Means na 530 104 transakcjach ze zbioru UCI Online Retail, zmieniając rozmiar zbioru treningowego od 1 000 do 100 000 wierszy. K-Means osiągał niższą inercję na odłożonym zbiorze testowym we wszystkich 24 konfiguracjach, ale przewaga mieściła się w granicach kilku procent. Wyniki zestawiono z metrykami Silhouette, Davies-Bouldin i ARI, aby pokazać kompromis między jakością a czasem działania.

## Problem
W praktyce (np. segmentacja klientów w handlu detalicznym) trzeba wybierać między pełnym K-Means a szybszym, przybliżonym Mini-Batch K-Means, często bez twardych danych o tym, ile jakości traci się na przyspieszeniu i jak zależy to od rozmiaru danych treningowych. Wiele porównań w literaturze opiera się na pojedynczych uruchomieniach i jednej metryce (zwykle inercji), co utrudnia rzetelną ocenę różnic.

## Metoda
- Dane: 530 104 transakcje z UCI Online Retail.
- Rozmiary zbioru treningowego od 1 000 do 100 000 wierszy; ocena na odłożonym (held-out) zbiorze.
- Warianty przestrzeni cech: dwie i trzy cechy.
- Parametr n_init równy 1 oraz 10.
- 30 sparowanych ziaren losowych (te same ziarna dla obu algorytmów), co pozwala na porównania parami i ocenę zmienności.
- Łącznie 24 konfiguracje eksperymentalne; metryki: inercja, Silhouette, Davies-Bouldin, ARI oraz czas działania.
Nowością nie jest algorytm, lecz staranny, powtarzalny protokół porównawczy z wieloma metrykami.

## Wyniki
- K-Means uzyskał niższą inercję na zbiorze testowym we wszystkich 24 konfiguracjach.
- Przewaga K-Means w inercji była niewielka — w granicach kilku procent.
- Autorzy zestawili inercję z Silhouette, Davies-Bouldin i ARI, wskazując, że sama inercja nie wystarcza do oceny jakości.
- Dokładne wartości czasów działania, przyspieszeń i pozostałych metryk nie były dostępne w źródle, z którego korzystano.

## Wnioski
Główne przesłanie: koszt jakościowy Mini-Batch K-Means bywa mały, więc przy dużych danych lub ograniczonym budżecie obliczeniowym jest to rozsądny wybór, a inercji nie należy interpretować w izolacji. Mocną stroną jest protokół (sparowane ziarna, wiele rozmiarów treningu, kilka metryk). Ograniczenia: jeden zbiór danych, niskowymiarowa przestrzeń cech (2–3 cechy), maksymalnie 100 000 wierszy treningowych — wnioski mogą nie przenosić się na dane wysokowymiarowe czy znacznie większe skale. Praca jest przydatna głównie dla praktyków segmentacji klientów i analityków danych decydujących o kompromisie dokładność/czas; bez pełnego tekstu nie da się ocenić wielkości przyspieszenia ani istotności statystycznej różnic.
