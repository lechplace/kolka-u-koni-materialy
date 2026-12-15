# Układ pracy magisterskiej: model predykcyjny

| Rozdział | Co w nim jest | Skąd to wziąć |
|---|---|---|
| 1. Wstęp | pytanie kliniczne, moment predykcji, przegląd modeli i ich błędów | literatura z DOI |
| 2. Materiał | pochodzenie danych, kryteria włączenia, definicja wyniku, lista predyktorów, braki | preregistracja, części 2 i 3 |
| 3. Metody | przygotowanie danych, model, walidacja, miary oceny, wielkość próby | preregistracja, część 5 |
| 4. Wyniki | opis grupy, AUC i kalibracja z 95% CI, analizy wrażliwości | notatnik |
| 5. Dyskusja | co wynik znaczy dla lekarza, porównanie z literaturą, ograniczenia | własne |
| Aneks | kod z DOI, preregistracja, odstępstwa, deklaracja użycia AI, lista TRIPOD+AI | portale otwartej nauki |

## Kolejność pracy

1. Zapisz pytanie i moment predykcji w jednym zdaniu.
2. Przy każdej zmiennej zapytaj: czy lekarz zna ją w tej chwili?
3. Napisz protokół i zarejestruj go, zanim zaczniesz modelować.
4. Podziel dane po pacjencie. Całą obróbkę rób wewnątrz podziału.
5. Podawaj przedziały ufności i kalibrację, nie samą trafność.
6. Opisz, czego model nie potrafi.
