# Abstrakt modelu predykcyjnego: przykład

Przykład z liczbami z wykładu. To wynik pokazowy, nie wynik badania. W nawiasach kwadratowych
jest to, czego jeszcze brakuje. Pełna lista wymagań: TRIPOD+AI, doi:10.1136/bmj-2023-078378.

**Tytuł.** Rokowanie przeżycia konia z kolką przy przyjęciu do kliniki: opracowanie i walidacja wewnętrzna modelu.

**Wprowadzenie.** Przy przyjęciu konia z kolką lekarz i właściciel szybko decydują o leczeniu.
Część opublikowanych modeli korzysta ze zmiennych znanych dopiero po operacji.

**Cel.** Opracować model, który przewiduje zgon albo eutanazję na podstawie badania przy przyjęciu.

**Metody.** Publiczny zbiór UCI Horse Colic (299 przyjęć, 283 konie). Wynik: zgon albo eutanazja.
Dziesięć predyktorów z badania klinicznego i laboratoryjnego. Regresja logistyczna, braki uzupełnione medianą.
Pięciokrotna walidacja krzyżowa z podziałem po koniu. Ocena: AUC [oraz kalibracja].

**Wyniki.** Zdarzenie wystąpiło w 121 przypadkach (40%). AUC wyniosło 0,80 [95% CI do policzenia],
a w pojedynczych grupach testowych od 0,67 do 0,89. Model wykrył 58% koni, które nie przeżyły (próg ryzyka 50%).

**Wnioski.** Badanie przy przyjęciu pozwala częściowo przewidzieć rokowanie. Model nie nadaje się jeszcze
do użycia w klinice: dane są z 1989 roku, każdy koń był operowany albo miał sekcję, a modelu nie sprawdzono
na koniach z innej kliniki.

**Rejestracja.** [adres i data rejestracji protokołu w OSF]
