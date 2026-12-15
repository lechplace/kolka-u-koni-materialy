# Prompty z wykładu

Oba działają w notatniku Colab. W nawiasach klamrowych są zmienne, które kod wstawia do promptu.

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

## 2. Szkic sekcji „Metody” i „Wyniki”

```text
Napisz po polsku szkic dwóch sekcji pracy magisterskiej: „Metody” i „Wyniki”.
Styl artykułu naukowego, zgodnie z wytycznymi TRIPOD+AI. Dodaj odwołania do literatury z DOI.

Dane: {zbiór, liczba przyjęć, koni i zdarzeń, braki}
Predyktory z badania przy przyjęciu: {lista}
Model: {model i przygotowanie danych}
Walidacja: {schemat i sposób podziału}

Wyniki:
{liczby policzone w notatniku}
```

**Jak sprawdzić:** porównaj każdą liczbę ze swoją tabelą i otwórz każde DOI. Jeśli DOI nie działa
albo prowadzi do innej pracy, usuń je.

## Zasady

- Podaj w prompcie swoje liczby. LLM ma je opisać, a nie wymyślić.
- Nie wklejaj danych właścicieli ani pacjentów, jeśli nie masz na to zgody.
- Zapisz nazwę i wersję modelu, datę i prompt. Przydadzą się w deklaracji użycia AI.
