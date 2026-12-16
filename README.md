# Kolka u koni: materiały z wykładu

[![Uruchom w Binderze](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/lechplace/kolka-u-koni-materialy/HEAD?labpath=kolka-u-koni.ipynb)

Materiały do wykładu „Model predykcyjny z pomocą AI od pytania klinicznego do publikacji
(przykład: kolka u koni)”, SGGW, 16.12.2026.

| Plik | Co to jest |
|---|---|
| `prezentacja.pdf`, `prezentacja.pptx` | slajdy z wykładu z linkami do notatników i narzędzi; oba pliki mają tę samą treść |
| `kolka-u-koni.ipynb` | notatnik: dane, pułapki, model, wyciek danych, SHAP, szkic tekstu z LLM; w każdej komórce z kodem prompt dla agenta AI |
| `prompty.md` | prompty z wykładu i sposób sprawdzania odpowiedzi |
| `szablon-preregistracji.md` | wypełniony szablon OSF dla danych wtórnych (wersja robocza) |
| `abstrakt.md` | przykładowy abstrakt modelu |
| `uklad-pracy.md` | układ pracy magisterskiej według zasad SGGW, z zasadami użycia AI |
| `praca-sggw.ipynb` | drugi notatnik: z gotowych wyników i listy literatury składa z LLM szkic pracy magisterskiej w układzie SGGW (plik Word) |
| `praca-szkic.docx` | przykład takiego szkicu z 17 zaznaczonymi błędami modelu |
| `wyniki/` | liczby i dwa wykresy, z których korzysta `praca-sggw.ipynb` |
| `requirements.txt`, `runtime.txt` | wersje bibliotek i Pythona |

## Jak uruchomić

**Google Colab.** Otwórz `kolka-u-koni.ipynb` i uruchamiaj komórki po kolei. Dane pobierają się same z UCI.
Komórki z LLM działają tylko w Colab.

**Binder, bez konta i bez instalacji.** Kliknij przycisk „launch binder” na górze tej strony, poczekaj na notatnik
i wybierz *Run → Run All Cells*. Binder odtwarza środowisko z plików `requirements.txt` i `runtime.txt`.
Pięć komórek z LLM pokaże błąd, bo `google.colab` działa tylko w Colab. Pozostałe policzą się do końca.
Sesja jest tymczasowa: znika po około 10 minutach bez pracy, więc zmieniony notatnik pobierz na dysk.

## Szkic pracy magisterskiej z LLM

[Otwórz `praca-sggw.ipynb` w Google Colab](https://colab.research.google.com/github/lechplace/kolka-u-koni-materialy/blob/main/praca-sggw.ipynb)
i uruchamiaj komórki po kolei. Każdy rozdział ma osobny prompt, a kod sprawdza liczby, cytowania i za mocne słowa.
Na końcu pobierasz plik Word. Wniosków LLM nie pisze: to zadanie autora.

- **Limit Gemini.** Notatnik wysyła do LLM około 10 długich zapytań, więc może zużyć dużą część limitu na Twoim koncie.
- **Tylko Colab.** W Binderze komórki z LLM nie działają, więc szkic tam nie powstanie.
- **Czego nie sprawdzono.** Szkic w tym repozytorium napisał Claude Haiku 4.5. Notatnika z Gemini w Colab jeszcze nie uruchomiono.

`praca-szkic.docx` pokazuje, jak czytać tekst z LLM. To nie jest wzór pracy. Żółte tło oznacza błąd modelu, a czerwony dopisek
mówi, co jest nie tak. Kontrola w kodzie nie zgłosiła żadnego z tych 17 błędów. Wykryło je dopiero czytanie zdanie po zdaniu.

## Po co zapisane wersje bibliotek

Ten sam kod, te same dane i to samo ziarno losowania, a wynik zależy od wersji bibliotek:

| Środowisko | AUC regresji logistycznej | Wykryte konie, które padły (próg 50%) |
|---|---|---|
| wersje z `requirements.txt`, Python 3.13 | 0,80 | 58% |
| inne wersje (scikit-learn 1.9.0, pandas 3.0.1, numpy 2.2.6), Python 3.11 | 0,81 | 55% |

## Ważne

To materiał dydaktyczny, a nie narzędzie kliniczne. Wyniki są pokazowe: dane są z 1989 roku,
a modelu nie sprawdzono na koniach z innej kliniki.

## Dane

McLeish M, Cecile M. 1989. Horse Colic. UCI Machine Learning Repository. doi:10.24432/C58W23, CC BY 4.0.

## Licencja

Kod (notatniki): MIT, plik `LICENSE`. Teksty i slajdy (`*.md`, `praca-szkic.docx`, `prezentacja.*`): CC BY 4.0,
https://creativecommons.org/licenses/by/4.0/. Licencja nie obejmuje logo Farmer Planner.

## Autor

Lech Hubicki, ORCID 0009-0008-1813-2331
