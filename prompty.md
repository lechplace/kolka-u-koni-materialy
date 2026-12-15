# Prompty z wykładu

Dwa pierwsze działają w notatniku Colab. W nawiasach klamrowych są zmienne, które kod wstawia do promptu.

## 1. Pytanie o zbiór danych

```text
Jesteś statystykiem weterynaryjnym. Mam zbiór UCI Horse Colic: {liczba wierszy} wierszy.
Kolumny: {nazwy kolumn}

Pierwsze wiersze (NaN = brak danych):
{5 pierwszych wierszy}

Odpowiedz krótko, po polsku:
1. Jak zakodowany jest wiek (age)?
2. W jakiej jednostce jest białko całkowite (total_protein) i jaki ma zakres?
3. Jaki odsetek wszystkich wartości to braki danych?
4. Czy każdy wiersz to inny koń?
5. Które kolumny lekarz zna dopiero po operacji albo sekcji?
```

**Jak sprawdzić:** każdą odpowiedź kodem na danych, a nie kolejnym pytaniem do LLM.

## 2. Szkic dwóch rozdziałów w układzie SGGW

```text
Napisz po polsku szkic dwóch rozdziałów pracy magisterskiej w układzie SGGW:
„Materiał i metodyka badań” oraz „Omówienie i dyskusja wyników”.
Styl artykułu naukowego, zgodnie z wytycznymi TRIPOD+AI. Dodaj odwołania do literatury z DOI.

Cel: {cel pracy}
Hipoteza: {hipoteza zapisana przed analizą}
W dyskusji odnieś się do hipotezy i podaj ograniczenia badania.

Dane: {zbiór, liczba przyjęć, koni i zdarzeń, braki}
Predyktory z badania przy przyjęciu: {lista}
Model: {model i przygotowanie danych}
Walidacja: {schemat i sposób podziału}

Wyniki:
{liczby policzone w notatniku}
```

**Jak sprawdzić:** porównaj każdą liczbę ze swoją tabelą i otwórz każde DOI. Jeśli DOI nie działa
albo prowadzi do innej pracy, usuń je.

## 3. Prompty do kodu

W notatniku `kolka-u-koni.ipynb` każda komórka z kodem zaczyna się od komentarza `# Prompt:`.
To polecenie, które możesz dać agentowi AI, żeby napisał taką komórkę. Dobre polecenie mówi:

- na jakich danych pracować i jak nazywają się zmienne,
- co policzyć i co pokazać,
- czego nie robić, np. „nic nie może być dopasowane poza pipeline'em”.

**Jak sprawdzić:** uruchom kod i porównaj wynik z notatnikiem. Agent może napisać komórkę inaczej,
ale liczba koni, zdarzeń i braków musi się zgadzać.

## Zasady

- Podaj w prompcie swoje liczby. LLM ma je opisać, a nie wymyślić.
- Nie wklejaj danych właścicieli ani pacjentów, jeśli nie masz na to zgody.
- Zapisz nazwę i wersję modelu, datę i prompt. Przydadzą się w deklaracji użycia AI.
