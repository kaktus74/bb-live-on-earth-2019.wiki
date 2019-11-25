# Zadanie 3 - zapisywanie danych w pliku

Bazując na programie https://github.com/kaktus74/bb-live-on-earth-2019/blob/master/src/sandbox/ephemboberexe.py
(możesz po prostu skopiować kod) napisz program który przez 10 minut, w odstępach 5s będzie zapisywał dane o lokalizacji ISS w pliku.
Każda linijka pliku powinna zawierać informację o dokładnej godzinie i czasie oraz współrzędne geograficzne stacji.
Nazwa pliku powinna wyglądać tak: `ISS_pozycje_<yyyy-mm-dd_HHMM>.txt`
gdzie `<yyyy-mm-dd_HHMM>` to data i czas rozpoczęcia zbierania danych.


Potrzebna wiedza:
- jak działa pętla
- jak zapisywac dane do pliku
- jak formatować napis


Inne wymagania:
- zainstalowana biblioteka _ephem_ do określania pozycji różnych obiektów astronomicznych, w tym ISS (na Twoim komputerze: `$ pip install ephem`, na astro-pi jest już zainstalowana)