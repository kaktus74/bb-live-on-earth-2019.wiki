## Operacje na plikach
*Uwaga!*
W Pythonie należy najpierw wywołać wymagane moduły:
```
import os
import os.path
```

```
Operacja                                     Bash                                         Python
-------------------------------------------------------------------------------------------------------------------

Pokaż gdzie jestem                           $ pwd                                        os.getcwd()
Pokaż co jest na gałęzi                      $ ls -la                                    
Przejdź do gałęzi 'dane'                     $ cd dane                                    os.chdir('dane')  
Przejdź do wyższej gałęzi                    $ cd ..                                      os.chdir('..')
Stwórz gałąź 'images_20191209'               $ mkdir images_20191209                      os.mkdir('images_20191209')
Stwórz nowy plik 'earth.jpg'                 $ touch earth.jpg                            plik = open('earth.jpg','w')
Dopisz 'Witam z pliku' do pliku              $ echo 'Witam z pliku' >> powitanie.txt      plik.write('Witam z pliku')
                                                                                          plik.flush()
Wypisz zawartość pliku                       $ cat powitanie.txt                          print(plik.readlines())
Zamknij plik                                                                              plik.close()
Podziel ścieżkę na folder i plik                                                          os.path.split('./dane/earth.jpg')
 
```

Podstawy Pythona:
```
Stwórz listę:
lista = [1,2,3]

Stwórz krotkę:
krotka = (1,2,3)

Pobierz 2.  element krotki/listy:
dugi = lista[1]
drugi = krotka[1]

Wygeneruj listę liczb całkowitych od 1 do 10:

dycha = range(1,11)

Wypisz elementy listy:

for x in lista:
  print(x)

Formatowanie napisów:
imie = 'Tila'
wiek = 9
powitanie = "Jestem %s i mam %d lat" % (imie, wiek)

albo nowocześniej (i czasem wygodniej):
powitanie = "Jestem {0} i mam {1} lat".format(imie, wiek)

Idź spać na 5s:
import time

time.sleep(5)


```
