Do komunikacji przez port szeregowy wykorzystaliśmy wcześniej przygotowane węzły z pakietu [node-red-node-serialport](https://flows.nodered.org/node/node-red-node-serialport). Do testowania tworzyliśmy wirtualny port szeregowy za pomocą narzędzia socat.

Bloki funkcjonalne specyficzne dla płytki Copernicus zostały wykonane przy pomocy funkcjonalności “subflows”, pozwalającej na zbudowanie grafu przepływu i zamknięcie go w nowym nazwanym węźle. Zaimplementowane zostały bloki:
#### 1. CopernicusState
przetwarza sygnały wysyłane przez układ na port szeregowy. W zależności od wartości bajtu, przekazuje na osobne wyjścia przetworzone wejście. Może to być np. boolean stan diody, lub wartość liczbowa z pokrętła.

![CopernicusState example](images/copernicus-state.png "Example usage")
#### 2. SetAngle
pozwala ustawić ramię silnika Servo do podanego kąta, dla ułatwienia przyjęliśmy, że na wejściu przyjmowane są wartości z zakresu 0-100, które są mapowane na odpowiedni zakres obsługiwany przez płytkę.

![SetAngle example](images/angle.png "Example usage")
#### 3. SetStateLED1
pozwala włączyć i wyłączyć LED1.

![SetStateLED1 example](images/state-led1.png "Example usage")
#### 4. SetStateLED2
pozwala włączyć i wyłączyć wielokolorowy LED2 dla wybranych wartości RGB, ustalanych za pomocą bloków pomocniczych. Pomocnicze bloki do budowania wejścia to _**setRedColor, setBlueColor, setGreenColor, buildColor**_.
Subflow _**buildColor**_ wysyła wiadomość z ustawioną flagą _**msg.complete**_, dzięki czemu _**SetStateLED2**_ wie, że może przekazać kompletną wiadomość na serial port.

![SetStateLED2 example](images/state-led2.png "Example usage")
#### 5. Query
pozwala wykonać zapytanie o stan danego rozszerzenia. Na wejściu pojawia się jeden z bloków flagowych identyfikujący dany zasób: _**Motion, Temperature, Knob, Button1, Button2, Light**_.

![Query example](images/query.png "Example usage")
#### 6. SubscribeBuilder
pozwala zasubskrybować się na zmiany stanu wybranych wcześniej rozszerzeń, identyfikowanych przez bloki flagowe, takie same jak dla **_Query_**. Polecenie subskrybcji wysyłane jest po otrzymaniu flagi **_msg.complete_** wysyłanej przez _**Subscribe**_.

![Subscribe example](images/subscribe.png "Example usage")