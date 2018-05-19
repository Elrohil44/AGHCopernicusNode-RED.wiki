NNarzędzie programistyczne, zbudowane na Node.js. Pozwala na tworzenie oprogramowania w przeglądarce, za pomocą grafów przepływu. 

Elementami grafu są bloki funkcjonalne, wykonujące zróżnicowane zadania. Każdy blok ma dobrze zdefiniowane zadanie, może otrzymać dane na wejściu, zrobić coś z nimi i przekazać dalej.

Kategoriami bloków są:
* wejście (inject, http, mqtt, serial, …)
* wyjście (j/w)
* funkcja (funkcja JS, delay, trigger, http request, switch, sort, …)
* społecznościowe (email, twitter)
* storage (file, tail)
* analiza (sentiment)
* zaawansowane (watch, feedparse, exec)

Dodatkowe bloki mogą być łatwo instalowane przez manager paczek npm, a   przeglądane w bibliotece flows.nodered.org.
Po przygotowaniu grafu, można go łatwo uruchomić za pomocą jednego kliknięcia.

Node-RED może pracować na komputerze lokalnym, w dockerze, na urządzeniach takich jak Raspberry Pi, BeagleBone Black, Android, lub w chmurze (IBM Bluemix, AWS, Azure, FRED).
