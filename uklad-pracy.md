# Układ pracy magisterskiej w SGGW: model predykcyjny

Kolejność rozdziałów ustala SGGW (zarządzenie Rektora nr 100 z 2021 r., § 7) [1].
Dwie ostatnie kolumny to propozycja, jak wypełnić ten układ, gdy praca opisuje model predykcyjny.

| Rozdział według SGGW | Co w nim jest | Skąd to wziąć |
|---|---|---|
| Spis treści | numeracja stron zaczyna się tutaj, od strony 7 | |
| Wstęp | pytanie kliniczne i moment predykcji; do czego użyto AI przy planie pracy i analizie | notatki z pracy z AI |
| Przegląd literatury | opublikowane modele i ich błędy; literatura polska i zagraniczna | każda pozycja z DOI, który się otwiera |
| Cel i zakres pracy | cel w jednym zdaniu, **hipoteza badawcza**, czego praca nie obejmuje | preregistracja, część 1 |
| Materiał i metodyka badań | pochodzenie danych, definicja wyniku, predyktory, braki, wielkość próby, model, walidacja, miary oceny | preregistracja, części 2, 3 i 5 |
| Omówienie i dyskusja wyników | opis grupy, AUC i kalibracja z 95% CI, analizy wrażliwości, porównanie z literaturą, ograniczenia | notatnik i własna ocena |
| Wnioski | odpowiedź na każdą hipotezę; co wynik znaczy dla lekarza, a czego nie znaczy | własne |
| Spis literatury | na końcu osobna część „Narzędzia generatywnej sztucznej inteligencji” | lista użytych narzędzi i wersji |
| Aneks (dodatek, SGGW go nie wymaga) | kod z DOI, preregistracja, odstępstwa, lista TRIPOD+AI | portale otwartej nauki |

Dziekan wydziału określa objętość pracy, tematykę i wymagania dotyczące piśmiennictwa.
Zapytaj o nie promotora, zanim zaczniesz pisać.

## Hipoteza: przykład z wykładu

Praca magisterska w SGGW musi mieć jasno określony cel i hipotezę badawczą [1]. Przy modelu predykcyjnym
hipoteza może dotyczyć jakości oceny, na przykład:

- Model bez zmiennych pooperacyjnych ma niższe AUC niż model, który je zna.
- SMOTE przed podziałem danych daje wyższy wynik niż SMOTE wykonany tylko w danych uczących.

Zapisz hipotezę przed analizą. Hipoteza dopisana do wyniku niczego nie sprawdza.

## Forma

- **Streszczenie:** do 1000 znaków, po polsku i po angielsku, razem z tytułem i słowami kluczowymi (do 6).
  To mniej niż w przykładzie z pliku `abstrakt.md`, więc trzeba go skrócić.
- **Tekst:** Times New Roman 12, odstęp 1,5 wiersza, wyjustowany. Przypisy dolne: 10.
- **Strona:** A4, marginesy górny i dolny 2,5 cm, wewnętrzny 3,5 cm, zewnętrzny 2,5 cm.
- **Wzory pierwszych stron i oświadczeń:** gotowy plik do edycji [2].

## Użycie AI w pracy

Zasady ustalają dwa dokumenty: zarządzenie nr 93 [3] i pismo okólne nr 9 [4], oba z 2024 r.

1. Na początku uzgodnij z promotorem, do czego wolno użyć AI.
2. Tekst wklejony bez zmian: cudzysłów i przypis. Przypis zawiera producenta, nazwę i wersję oraz datę,
   np. „Google, Gemini 3.8 Flash, 2026-12-16”.
3. Tekst przerobiony: przypis zaczyna się od słów „Fragment powstał przy wykorzystaniu…”.
4. Tabela, wykres albo obraz z AI: to samo w podpisie.
5. Pomoc AI przy pytaniach badawczych, planie, analizie i wnioskowaniu: opis we wstępie.
6. Źródło podane przez AI: najpierw sprawdź, potem cytuj. W próbie przed wykładem dwa z czterech DOI
   podanych przez model nie istniały.
7. Do publicznych narzędzi AI nie wklejaj danych osobowych, danych objętych tajemnicą ani cudzych utworów,
   np. artykułów w PDF. Karta pacjenta z kliniki zwykle zawiera dane właściciela.

Treść z AI bez oznaczenia nie jest uznawana za Twoją i grozi za nią odpowiedzialność dyscyplinarna.

## Artykuł zamiast tradycyjnej pracy

Pracą magisterską może być też opublikowany artykuł [1, § 2]:

- czasopismo jest w wykazie ministra, a artykuł jest wydany albo ma już DOI,
- autorów jest najwyżej dwoje, a wkład studenta to co najmniej 50%,
- wniosek do prodziekana składasz co najmniej semestr przed planowanym końcem studiów.

## Weterynaria

Studia na kierunku weterynaria nie kończą się egzaminem dyplomowym [5, § 37]. Pracę można napisać w ramach
przedmiotu „Indywidualny projekt badawczy” w 11. semestrze (20 ECTS ponad program). Kończy się on publikacją
i obroną pracy dyplomowej, której uczelnie wymagają przy naborze na studia doktoranckie [6].

## Kolejność pracy

1. Zapisz pytanie i moment predykcji w jednym zdaniu.
2. Przy każdej zmiennej zapytaj: czy lekarz zna ją w tej chwili?
3. Zapisz hipotezę i protokół. Zarejestruj je, zanim zaczniesz modelować.
4. Podziel dane po pacjencie. Całą obróbkę rób wewnątrz podziału.
5. Podawaj przedziały ufności i kalibrację, nie samą trafność.
6. Opisz, czego model nie potrafi.

## Źródła

Stan na 15.12.2026. Przed złożeniem pracy sprawdź aktualne wersje na stronie
[Centralnego Dziekanatu](https://centralny-dziekanat.sggw.edu.pl/sprawy-studenckie/dyplomowanie/).

1. [Zarządzenie nr 100 Rektora SGGW z 22.09.2021](https://www.sggw.edu.pl/wp-content/uploads/2021/11/Zarzadzenie-Nr-100-Rektora-SGGW-z-dnia-22-wrzesnia-2021-r.-w-sprawie-wprowadzenia-Wytycznych-dotyczacych-przygotowywania-prac-dyplomowych-w-Szkole-Glownej-Gospodarstwa-Wiejskiego-w-Warszawie1.pdf), wytyczne przygotowania prac dyplomowych.
2. [Załączniki do zarządzenia nr 100 do edycji](https://sggw.edu.pl/wp-content/uploads/2024/11/zarzadzenie-nr-100-Zalaczniki-edytowalne-wprowadzenia-wytycznych-Praca-dyplomowa.docx), plik Word.
3. [Zarządzenie nr 93 Rektora SGGW z 30.09.2024](https://www.sggw.edu.pl/wp-content/uploads/2024/11/Zarzadzenie-Nr-93-Rektora-Szkoly-Glownej-Gospodarstwa-Wiejskiego-w-Warszawie-z-dnia-26-wrzesnia-2024-r.-5.pdf), zasady wykorzystania generatywnej AI.
4. [Pismo okólne nr 9 Rektora SGGW z 7.12.2024](https://bg.sggw.edu.pl/wp-content/uploads/sites/57/2025/07/Pismo-okolne-Nr-9-Rektora-SGGW-w-Warszawie-z-dnia-7-grudnia-2024-r.pdf), sposób oznaczania treści z AI.
5. [Regulamin studiów w SGGW](https://www.sggw.edu.pl/wp-content/uploads/2026/05/Zalacznik-do-Uchwaly-nr-76-2025_2026-w-sprawie-zmian-w-Regulaminie-Studiow.pdf), uchwała nr 76-2025/2026.
6. [Program studiów, kierunek weterynaria, 2025/2026](https://bip2.sggw.edu.pl/wp-content/uploads/sites/34/2025/03/z17-US_70-weterynariaPL-jm-S-25_26.pdf), semestr 11.
