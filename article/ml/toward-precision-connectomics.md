# Toward Precision Connectomics: Individualized Parcellation Provides More Reliable and Behaviorally Relevant Brain Network Representations

Źródło: https://doi.org/10.1002/hbm.70716
Data opracowania: 2026-12-18

> Uwaga: Nie udało się uzyskać dostępu do pełnego tekstu ani do strony wydawcy (Wiley). Wyszukiwarka nie zwróciła też abstraktu. Opracowanie opiera się wyłącznie na krótkiej notce z repozytorium (streszczenie abstraktu) oraz na ogólnej wiedzy o wymienionych metodach. Nie podano żadnych liczb, bo żadnych nie udało się zweryfikować w źródle.

## Abstract
Autorzy systematycznie porównują pięć metod indywidualnej parcelacji kory mózgowej (SLIC, HFR, GPIP, MSHBM, MSBP) z dwoma popularnymi atlasami grupowymi. Oceniają je w trzech wymiarach: jednorodność funkcjonalna parceli, powtarzalność reprezentacji sieciowych oraz trafność predykcji zachowania. Parcelacje indywidualne dają bardziej jednorodne funkcjonalnie regiony niż szablony grupowe. Ich przewaga w powtarzalności i predykcji zależy jednak od metody i od przyjętej metryki.

## Problem
Analizy konektomu oparte na fMRI zwykle korzystają z grupowych atlasów parcelacji, które zakładają tę samą topografię obszarów u każdej osoby. Organizacja funkcjonalna kory różni się jednak między ludźmi. Atlas grupowy może więc mieszać sygnały z różnych obszarów funkcjonalnych, co obniża jakość estymat łączności i osłabia ich związek z zachowaniem. Powstało wiele metod parcelacji indywidualnej, ale brakowało ich porównania w jednolitym protokole i na wielu kryteriach jednocześnie. Ocena na jednym kryterium może prowadzić do mylących rankingów.

## Metoda
- Porównano pięć metod indywidualnej parcelacji o różnych założeniach. Część działa od podstaw na danych osoby (np. SLIC, oparty na klastrowaniu typu superwoksele/superpiksele). Część dopasowuje priory grupowe do danych osoby (GPIP startuje od atlasu grupowego i iteracyjnie go dostosowuje). Część to modele hierarchiczne bayesowskie (MSHBM).
- Punktem odniesienia były dwa szeroko stosowane atlasy grupowe.
- Kryteria oceny:
  1. jednorodność funkcjonalna (spójność połączeń wewnątrz parceli),
  2. powtarzalność (test-retest), osobno dla estymat łączności funkcjonalnej i globalnych własności grafowych,
  3. trafność predykcji miar behawioralnych z łączności.
- Nowością jest wielokryterialne porównanie w jednym schemacie, a nie zaproponowanie nowego algorytmu.

## Wyniki
W dostępnym materiale nie było konkretnych liczb, dlatego nie podaję wartości. Główne ustalenia jakościowe:
- Wszystkie parcelacje indywidualne dają wyższą jednorodność połączeń niż atlasy grupowe.
- Powtarzalność silnie zależy od metody i metryki. SLIC i GPIP dają najstabilniejsze estymaty łączności funkcjonalnej. HFR daje najwyższą powtarzalność globalnych własności grafowych.
- W predykcji zachowania najlepiej wypadają metody łączące priory grupowe z organizacją indywidualną (GPIP, MSHBM).

## Wnioski
Główny wniosek: parcelacja indywidualna jest korzystna, ale nie istnieje jedna najlepsza metoda. Wybór powinien zależeć od celu analizy:
- do stabilnych macierzy łączności: SLIC lub GPIP,
- do topologii grafu: HFR,
- do modeli predykcyjnych zachowania: metody hybrydowe, czyli priory grupowe plus dopasowanie indywidualne.

Metodologicznie to dobra lekcja ewaluacji klastrowania: ranking metod zmienia się zależnie od tego, czy mierzymy spójność, stabilność, czy wartość predykcyjną.

Ograniczenia, których bez pełnego tekstu nie da się ocenić:
- zbiór danych i jego wielkość,
- ilość danych fMRI na osobę,
- rozdzielczość parcelacji,
- model predykcyjny,
- istotność statystyczna różnic.

Praktycznie praca jest najbardziej przydatna dla zespołów robiących analizy indywidualne (precision fMRI, biomarkery). Tam wybór parcelacji realnie wpływa na rzetelność wniosków.
