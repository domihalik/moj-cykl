# Mój cykl

Prywatny kalendarz cyklu menstruacyjnego, który **nie wysyła twoich danych nigdzie**.

**Wersja online: [mojcykl.vercel.app](https://mojcykl.vercel.app)**

- Nie ma serwera, konta, analityki ani zewnętrznych skryptów czy fontów.
- Wpisy zapisują się tylko na twoim urządzeniu: w przeglądarce (localStorage) albo w wybranym przez ciebie pliku.
- W Chrome i Edge możesz wskazać plik na dysku (np. `Dokumenty/moj-cykl.json`), a każda zmiana zapisze się w nim automatycznie. W Brave trzeba najpierw włączyć `brave://flags/#file-system-access-api`. W innych przeglądarkach możesz pobrać kopię danych do pliku i ją wczytać.
- Cały kod to jeden plik: [`index.html`](index.html). Każdy może sprawdzić, że nic nie wychodzi do internetu.

## Co potrafi

- Zaznaczanie w kalendarzu dni miesiączki, objawów i pozytywnych testów owulacyjnych (LH).
- Prognoza następnej miesiączki, owulacji i dni płodnych, oparta na badaniach:
  - okno płodne: Wilcox i in., *NEJM* 1995
  - faza lutealna: Bull i in., *npj Digital Medicine* 2019
  - zmienność owulacji: Wilcox i in., *BMJ* 2000
  - nieregularne cykle: FIGO 2018
- Historia cykli: długość każdego cyklu na tle średniej, owulacja z testów LH i najczęstsze objawy.
- „Jak możesz się czuć”: dla wybranego dnia faza cyklu, objawy, które powtarzały się u ciebie w poprzednich cyklach w tym momencie, oraz ogólne informacje o tej fazie.

> Prognozy to tylko szacunek. Nie są metodą antykoncepcji ani poradą medyczną.

## Decyzje produktowe

- **Bez Vercel Analytics.** Brief traktuje analitykę jako opcjonalną. Pominęłam ją świadomie, bo obietnica aplikacji brzmi „nic nie wychodzi do internetu”, a w aplikacji o zdrowiu nawet anonimowe statystyki odwiedzin podważają zaufanie.
- **Bez konta i chmury.** Dane o cyklu są wrażliwe, więc zostają na twoim urządzeniu.

## Uruchomienie

Wejdź na [mojcykl.vercel.app](https://mojcykl.vercel.app) albo otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować.

Projekt na zadanie domowe z kursu Product Lab AI.
