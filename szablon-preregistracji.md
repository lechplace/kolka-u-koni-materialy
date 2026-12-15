# Preregistracja: rokowanie u koni z kolką przy przyjęciu do kliniki

**Wersja robocza z 15.12.2026. Niezarejestrowana.** Przykład z wykładu na SGGW.
Pytania pochodzą z szablonu OSF „Secondary Data Preregistration” (dane wtórne, czyli zebrane wcześniej
przez kogoś innego). Miejsca oznaczone **[do rozstrzygnięcia]** trzeba zamknąć przed rejestracją:
zarejestrowanego protokołu nie da się usunąć.

## 1. Study Information (o badaniu)

**Research questions (pytania badawcze)**

1. Jak dobrze badanie przy przyjęciu do kliniki pozwala przewidzieć, czy koń z kolką przeżyje?
2. O ile wynik modelu zawyżają dwa błędy: zmienne znane dopiero po operacji albo sekcji
   oraz sztuczne przypadki (SMOTE) dodane przed podziałem danych?

**Hypotheses (hipotezy)**

- H1. Model bez zmiennych pooperacyjnych ma niższe AUC niż model, który je zna.
- H2. SMOTE przed podziałem danych daje wyższy wynik niż SMOTE wykonany tylko w danych uczących.

Kierunek obu efektów znamy już z analizy wstępnej (część 4), więc nie są to w pełni niezależne przewidywania.

## 2. Data Description (dane)

**Datasets used (zbiór):** UCI Horse Colic, McLeish i Cecile, 1989, doi:10.24432/C58W23.
Plik uczący: 300 wierszy, 299 z wynikiem, 283 konie, 121 zdarzeń. Plik testowy: 68 wierszy, 67 z wynikiem.

**Data availability (dostępność):** zbiór jest publiczny, licencja CC BY 4.0.

**Data access (dostęp):** https://archive.ics.uci.edu/dataset/47/horse+colic

**Data identifiers (identyfikatory):** DOI jak wyżej. SHA-256 pliku testowego:
`2c14b28c71da2a4778a6f161819804e032545a1c13f73fddf5d5b220c7ae3853`.

**Access date (data pobrania):** listopad 2026 **[do rozstrzygnięcia: dokładny dzień]**.

**Data collection procedures (jak zebrano dane):** przypadki kolki opisane przez twórców z Uniwersytetu
w Guelph. Dokumentacja nie podaje kliniki ani lat. Każdy koń był operowany albo miał sekcję,
więc zbiór nie opisuje wszystkich koni z kolką.

**Codebook (opis zmiennych):** plik `horse-colic.names` z UCI. Poprawki do niego są w części 3.

## 3. Variables (zmienne)

**Manipulated variables (zmienne kontrolowane przez badacza):** nie dotyczy, badanie obserwacyjne.

**Measured variables (zmienne mierzone)**

- *Wynik:* przeżył = 0; padł albo eutanazja = 1.
- *Predyktory:* tylko to, co lekarz zna przy przyjęciu: badanie kliniczne, hematokryt, białko całkowite,
  paracenteza. Około 10 zmiennych. **[do rozstrzygnięcia: lista z uzasadnieniem klinicznym i kodowaniem]**
- *Wykluczone, bo znane po operacji albo sekcji:* `surgery`, `surgical_lesion`, `lesion_1`, `lesion_2`,
  `lesion_3`, `cp_data`. Wykluczony też identyfikator `hospital_number`.
- *Poprawki danych:* wiek zakodowany 1/9 zamiast 1/2; białko powyżej 15 to g/l, dzielimy przez 10;
  czas kapilarny = 3 nie występuje w dokumentacji, traktujemy jako brak.

**Missing data (braki):** wielokrotna imputacja wewnątrz każdego podziału. Zakładamy, że braki zależą
od tego, co widać w danych (MAR). To może nie być prawda, bo o zleceniu badania decyduje lekarz.
Analiza wrażliwości: kompletne przypadki (z przyjęcia jest ich tylko 6 wierszy, więc na ograniczonym zestawie zmiennych).
**[do rozstrzygnięcia: liczba imputacji; czy model imputacji zna wynik]**

**Unit of analysis (jednostka analizy):** koń, nie wiersz. 16 numerów występuje dwa razy,
a 14 z tych par to prawie identyczne kopie. Dzielimy i losujemy po `hospital_number`.
**[do rozstrzygnięcia: czy zostawić jeden rekord na konia]**

**Statistical outliers (wartości odstające):** nie usuwamy poza poprawkami opisanymi wyżej.

**Sampling weights (wagi próby):** brak.

## 4. Knowledge of Data (co już wiemy o danych)

**Prior publication (wcześniejsze publikacje i prezentacje):** wyniki pokazowe przedstawiono
na wykładzie na SGGW 16.12.2026, przed rejestracją.

**Prior knowledge (wcześniejsza wiedza):** plik uczący analizowaliśmy dwa razy: wstępnie 9.11.2026
i w notatniku do wykładu 13.12.2026. Liczby poniżej pochodzą z notatnika; wyniki wstępne były podobne.

- Regresja logistyczna na 10 zmiennych z przyjęcia: AUC około 0,80.
- Trafność maleje z 83% do 72%, gdy usuwamy SMOTE sprzed podziału i zmienne pooperacyjne.
- Najważniejsze zmienne w modelu: hematokryt, silny ból, chłodne kończyny, tętno.
- Z pliku testowego widzieliśmy tylko rozkłady pojedynczych zmiennych, bez związku z wynikiem.

Poprawki danych z części 3 i oczekiwane AUC powstały po kontakcie z danymi.

## 5. Analyses (analiza)

**Statistical models (modele):** główny: regresja logistyczna z karą (ridge albo LASSO
**[do rozstrzygnięcia]**). Porównawczy: gradient boosting. Bez SMOTE. Walidacja wewnętrzna: bootstrap
z korektą optymizmu, B = 2000, losujemy konie. Potem model zamrażamy i jeden raz sprawdzamy na pliku testowym,
bez 3 koni wspólnych z plikiem uczącym i bez poprawek po wyniku.

**Effect size (wielkość efektu):** AUC, nachylenie kalibracji, kalibracja ogólna i wynik Briera,
każde z 95% CI; wykres kalibracji; analiza krzywej decyzyjnej.

**Statistical power (wielkość próby):** metoda Rileya. Przy 121 zdarzeniach i oczekiwanym AUC 0,80
model udźwignie około 10 parametrów. Jedno z kryteriów wymaga około 370 koni, czyli więcej, niż mamy.
To ograniczenie badania.

**Inference criteria (jak wnioskujemy):** z przedziałów ufności, bez progu p < 0,05.
Trafność podajemy tylko do porównania z literaturą.

**Assumption violation / non-convergence (gdy model zawiedzie):** **[do rozstrzygnięcia]**

**Reliability and robustness (analizy wrażliwości):** sam zgon, z wyłączeniem koni po eutanazji;
wynik trójklasowy; białko powyżej 15 jako brak danych; kompletne przypadki.

**Exploratory analysis (analizy eksploracyjne):** konie młode i dorosłe, tylko opis, bo młodych jest 24.

## Odstępstwa

Każdą zmianę po rejestracji zapisujemy z datą i powodem.
