Do komunikacji przez port szeregowy wykorzystaliśmy wcześniej przygotowane węzły z pakietu [node-red-node-serialport](https://flows.nodered.org/node/node-red-node-serialport). Do testowania tworzyliśmy wirtualny port szeregowy za pomocą narzędzia socat.

Bloki funkcjonalne specyficzne dla płytki Copernicus zostały wykonane przy pomocy funkcjonalności “subflows”, pozwalającej na zbudowanie grafu przepływu i zamknięcie go w nowym nazwanym węźle. Zaimplementowane zostały bloki:
#### 1. CopernicusState
przetwarza sygnały wysyłane przez układ na port szeregowy. W zależności od wartości bajtu, przekazuje na osobne wyjścia przetworzone wejście. Może to być np. boolean stan diody, lub wartość liczbowa z pokrętła.
![CopernicusState example](images/copernicus-state.png "Example usage")