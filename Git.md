## Git

Więcej szczegółó znajdziecie tutaj: https://rogerdudler.github.io/git-guide/index.pl.html

Teraz wystarczą nam podstawowe rzeczy:


### Publikowanie zmian

**plik lokalny** --add--> **indeks** --commit--> **repozytorium lokalne** --push--> **repozytorium zdalne** 


`$ git add zmieniony-lub-nowy-plik.py`

(Teraz plik jest oznaczony do wysłania - lezy w indeksie, ale można zrezygnować ze zmian)

`$ git commit -m "Opis zmian"`

(Teraz plik jest w lokalnym repozytorium)

`$ git push origin moja_gałąź`

(Teraz plik jest na serwerze i jest widoczny dla innych)

### Pobieranie zmian od innych:

**folder lokalny** <--pull-- **repozytorium zdalne** 

`$ git pull`

