# Taroc: Pinpointing Carpet-Bombing DDoS via Prefix-Hierarchy Aggregation

Źródło: https://doi.org/10.1145/3843179.3858040
Data opracowania: 2026-12-18

> Uwaga: nie udało się dostać do pełnego tekstu ani do strony wydawcy. Z tej sesji nie było połączenia z dl.acm.org, doi.org ani api.crossref.org, a wyszukiwarka nie znalazła żadnego źródła, które wymienia Taroc z nazwy. Opracowanie opiera się tylko na krótkiej notce z repozytorium (ml/2026-12-06.md), która streszcza abstrakt. Szczegóły metody poniżej to ogólny opis i nie pochodzą z tekstu artykułu. Wszystkie liczby pochodzą z tej notki.

## Abstract
Autorzy przedstawiają Taroc, nienadzorowany detektor ataków DDoS typu carpet bombing. Taki atak rozkłada ruch na wiele adresów docelowych, więc omija reguły liczone dla pojedynczego hosta. Taroc agreguje pakiety według podprefiksów już w data plane. Control plane uczy się normalnego profilu ruchu każdego prefiksu, wykrywa w nim anomalie i przypisuje je do konkretnych przepływów. Na realnych nagraniach ataków wmieszanych w ruch legalny system osiąga 95–97% F1 i wypada lepiej niż trzy metody odniesienia.

## Problem
W klasycznej detekcji DDoS progi ustawia się dla każdego adresu docelowego, np. pakiety albo bajty na sekundę dla jednego hosta. Przy carpet bombingu atakujący rozkłada wolumen na całą podsieć, np. od /20 do /16. Każdy host dostaje wtedy ruch poniżej progu, choć łącznie ruch przeciąża łącze albo infrastrukturę. Proste agregowanie na stałym poziomie (np. /24) też nie wystarcza. Zbyt drobna agregacja nie zobaczy ataku, a zbyt gruba rozmyje sygnał w ruchu legalnym i nie pokaże, które przepływy filtrować. Do tego w praktyce zwykle nie ma etykiet, więc klasyfikator nadzorowany niewiele pomoże.

## Metoda
Według dostępnego opisu metoda ma dwie warstwy.
- **Data plane:** pakiety są zliczane w obrębie podprefiksów, czyli według hierarchii adresów docelowych, a nie dla każdego hosta osobno. Pozwala to na pracę z prędkością łącza. Prawdopodobnie robi się to na przełącznikach programowalnych, ale notka tego nie potwierdza.
- **Control plane:** dla każdego prefiksu powstaje model normalnego ruchu. Odchylenie od tego modelu oznacza prefiks jako anomalny. Potem anomalia jest przypisywana do konkretnych przepływów, co pozwala precyzyjnie zareagować.

Nowością jest to, że detekcja opiera się na naturalnej hierarchii adresów IP, a nie na gęstości w przestrzeni cech. Całość działa bez nadzoru. Notka nie podaje szczegółów modelu profilu, metody wyboru poziomu agregacji ani kosztu zasobów.

## Wyniki
- Na realnych nagraniach ataków carpet bombing wmieszanych w ruch legalny F1 wynosi **95–97%**. Wynik utrzymuje się, gdy atakowany obszar rośnie z **/20 do /16**.
- Taroc wypada lepiej niż **trzy metody bazowe**. Notka nie podaje ich nazw ani wyników.
- Brak dostępnych danych o opóźnieniu wykrycia, zużyciu pamięci w data plane ani odsetku fałszywych alarmów osobno.

## Wnioski
Praca pokazuje, że przy atakach rozproszonych po wielu adresach liczy się przede wszystkim właściwy poziom agregacji. Jeśli dobrze dobrać poziom w hierarchii prefiksów, model nienadzorowany wystarcza tam, gdzie brakuje etykiet. Stabilny F1 przy rosnącym zasięgu ataku sugeruje, że metoda dobrze się skaluje. Rozwiązanie ma sens praktyczny dla operatorów ISP, sieci szkieletowych i dostawców ochrony anty-DDoS z infrastrukturą programowalną.

Ograniczenia, których bez pełnego tekstu nie da się ocenić:
- wymagania sprzętowe data plane,
- odporność na ataki, które celowo udają normalny profil prefiksu,
- zachowanie przy dużej zmienności ruchu legalnego, np. przy flash crowd,
- dobór i siła trzech baseline'ów.

Zanim ktoś oprze się na tych wynikach, warto przeczytać pełny artykuł.
