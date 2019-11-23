## Zadanie

Napisz program który wykona n rzutów kostką, zsumuje ich wyniki i wypisze na ekranie. Wyniki kolejnych rzutów oraz ich sumę wypisz na ekranie.

Przykładowy wynik działania programu mógłby wyglądać tak dla n=3:
```
Rzut 1, wynik  :  6
Rzut 2, wynik  :  2
Rzut 3, wynik  :  6
-------------------
Suma wyników   : 14

```

Zapisz program w pliku `src/zadania/zad2_rzut_kostką_<nickname>.py` , np. `src/zadania/zad2_rzut_kostką_kaktus74.py` zapisz w lokalnym repozytorium, a potem wyślij na serwer. 

## Pomoc
Aby uzyskać liczbę losową w pythonie należy:
- zaimportować bibliotekę liczb losowych: `import random`
- użyć funkcji `random.randint(a,b)` która zwraca losową liczbę z zakresu [a,b]

Do wyświetlania wyników wygodnie jest posłużyć się szablonem napisu i metodą format. Dokładnie jest to opisane [tutaj](https://www.flynerd.pl/2017/01/python-3-formatowanie-napisow.html). 

Przyda się też znajomość pętli `for` opisana [tutaj](https://www.flynerd.pl/2018/05/python-7-petla-for-python.html)