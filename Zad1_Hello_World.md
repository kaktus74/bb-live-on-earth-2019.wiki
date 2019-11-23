## Wymagania
- Python 3.x
- Git Bash
- Aktywne konto na GitHubie

## Zadanie 1
Napisz program w pythonie, który wypisze zdanie "Witaj świecie!" na ekran. Podziel się programem z innymi przez serwis GitHub.

Co trzeba zrobić:

- sklonuj repozytorium z githuba https://github.com/kaktus74/bb-live-on-earth-2019
- przełącz się na swoją gałąź `git checkout <nazwa gałęzi>` . Stworzyłem dla każdego osobną gałąź:
  - boberexe
  - dzemoladka
  - hugin66
  - mathie6
  - nakropek

- stwórz plik `src/zadania/zad1_<nick>.py` np. `src/zadania/zad1-hugin66.py`
- w pliku wpisz kod pythona, uruchom, sprawdź czy działa
- zapisz zmiany
- dodaj plik do lokalnego repozytorium, a następnie wyślij na serwer

Uwaga! Jeśli robisz to pierwszy raz, to git poprosi o uzupełnienie nazwy użytkownika i email. Należy wywołać:
```
$  git config --global user.name "Iks" 
$  git config --global user.email "iks@somewhere.com" 
```
Od tej pory git zna Cię z imienia i adresy email :)

```
$ git add src/zadania/zad1-hugin66.py
$ git commit -m "Zad1"
$ git push origin hugin66
```
Powodzenia!
Pamiętaj, że niezbędną wiedzę znajdziesz w linkach [tutaj](Home)