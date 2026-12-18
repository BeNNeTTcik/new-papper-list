# HSTCP++: Hybrid Semantic-Topic Clustering with exPlainability – A Malicious Content Detection Framework in Social Networks

Źródło: https://doi.org/10.58346/jowua.2026.i4.199
Data opracowania: 2026-12-18

> Uwaga: Pełny tekst artykułu był niedostępny. doi.org, strona wydawcy (jowua.com) i Crossref są zablokowane w ustawieniach sieci tej sesji, a wyszukiwarka nie zwróciła żadnych fragmentów pracy. Opracowanie opiera się wyłącznie na wcześniejszej notatce w repozytorium (ml/2026-12-14.md), która wygląda na streszczenie abstraktu. Szczegółów niewymienionych w tej notatce (zbiorów danych, liczby języków, konkretnych baseline'ów, hiperparametrów) nie podaję.

## Abstract
Autorzy proponują HSTCP++, potok do wykrywania szkodliwych treści w serwisach społecznościowych. Łączy on wielojęzyczne osadzenia semantyczne, odkrywanie struktury tematycznej przez UMAP + HDBSCAN, klasyfikację hybrydową (klasyczne ML plus GPT-4), wskaźnik Semantic Threat Index oraz generowanie wyjaśnień. W walidacji pięciokrotnej framework osiąga F1 = 0,92 ogółem i 0,88 w ustawieniu międzyjęzykowym. Wynik jest statystycznie istotnie lepszy od baseline'ów klasycznych, transformerowych i generatywnych.

## Problem
Szkodliwe treści w mediach społecznościowych są wielojęzyczne, zmieniają się tematycznie i często są zakamuflowane. Detektory oparte na pojedynczym klasyfikatorze, zarówno klasycznym, jak i transformerowym lub generatywnym, słabo uogólniają się między językami. Rzadko też dają zrozumiałe uzasadnienie decyzji, a moderatorzy go potrzebują. Luka, którą adresuje praca, to brak spójnego frameworku, który łączy strukturę semantyczno-tematyczną danych, skuteczną klasyfikację i wyjaśnialność.

## Metoda
- **Osadzenia wielojęzyczne:** posty trafiają do wspólnej przestrzeni semantycznej niezależnej od języka.
- **Odkrywanie struktury:** redukcja wymiarowości UMAP, a potem klastrowanie gęstościowe HDBSCAN wyłaniają grupy tematyczne. Klastry nie są celem samym w sobie. Strukturyzują dane przed klasyfikacją i są źródłem kontekstu do wyjaśnień.
- **Klasyfikacja hybrydowa:** klasyczne modele ML działają razem z GPT-4.
- **Semantic Threat Index:** wskaźnik oceniający poziom zagrożenia treści. Dokładnej definicji nie znam.
- **Moduł wyjaśnień:** generuje uzasadnienia decyzji.

Nowością jest połączenie tych elementów w jeden potok, a nie żaden pojedynczy komponent.

## Wyniki
- F1 = 0,92 ogółem i 0,88 międzyjęzykowo (5-krotna walidacja krzyżowa).
- Przewaga nad baseline'ami klasycznymi, transformerowymi i generatywnymi jest istotna statystycznie (p < 0,001).
- Czas przetwarzania rośnie liniowo z liczbą postów.
- W badaniu ablacyjnym usunięcie któregokolwiek komponentu, w tym etapu odkrywania struktury semantycznej, pogarsza jakość klasyfikacji.

Wyników poszczególnych baseline'ów, nazw zbiorów danych ani bezwzględnych czasów nie widziałem w dostępnym źródle.

## Wnioski
Praca to dobry przykład użycia klastrowania w przestrzeni osadzeń (UMAP-HDBSCAN) jako warstwy pośredniej, która jednocześnie poprawia klasyfikację i daje materiał do wyjaśnień. Ograniczenia, przynajmniej z perspektywy samego streszczenia:
- zależność od GPT-4 oznacza koszt, opóźnienia i ryzyko braku powtarzalności, co jest istotne przy moderacji na dużą skalę;
- jakość wyjaśnień generowanych przez LLM trzeba zweryfikować z udziałem ludzi;
- nie wiadomo, jak framework radzi sobie z dryfem tematów w czasie ani z atakami adwersarialnymi;
- spadek z 0,92 do 0,88 F1 międzyjęzykowo sugeruje, że transfer między językami nadal jest słabszym ogniwem.

Rozwiązanie ma sens praktyczny dla zespołów trust & safety, które moderują treści wielojęzyczne i potrzebują audytowalnych decyzji. Przed wdrożeniem warto jednak sprawdzić pełny tekst: dane, protokół i definicję Semantic Threat Index.
