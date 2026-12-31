# CappyDiploma – dyplomy dla całej klasy naraz

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyDiploma na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappydiploma/)

**Aplikacja: https://app.cappysoft.pl/CappyDiploma/**

Narzędzie dla nauczyciela. Wybierasz szablon, wklejasz listę osób i drukujesz dyplomy albo podziękowania dla wszystkich.

Otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować ani zakładać konta. Aplikacja działa po polsku i po angielsku.

## Co jest w środku

- **10 szablonów:** z kapibarą, klasyczne i proste, na kartkę poziomą lub pionową.
- **Osoby:** lista wklejona z arkusza, z pliku CSV albo z listy klasy. Dodatkowe kolumny można wstawić do napisu.
- **Odmiana imion i nazwisk:** „dla Ani Kowalskiej”, „przyznajemy Janowi Nowakowi”. Formy, których aplikacja nie jest pewna, są zaznaczone do sprawdzenia.
- **Wygląd:** przesuwanie napisów, czcionki, kolory, logo, podpis i pieczęć z pliku. Długie nazwiska same się zmniejszają albo przechodzą do drugiego wiersza.
- **Druk:** A4 albo dwa dyplomy A5 na kartce ze znacznikami cięcia. Każdy dyplom można też zapisać jako obraz PNG.
- **Własne szablony** z zapisem do pliku.

## Dane

Lista osób i szablony zostają w przeglądarce na tym komputerze. Nic nie jest wysyłane.

## Testy

    node tools/test.js
    node tools/przegladarka.js

Drugi wymaga Chrome. `node tools/ogladanie.js` zapisuje zrzuty ekranów w `tools/out`.

Licencja MIT. © 2026 [CappySoft.pl](https://cappysoft.pl/)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyDiploma/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
