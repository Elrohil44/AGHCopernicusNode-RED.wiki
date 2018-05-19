# CopernicusState
Funkcjonalność subflow oznacza, że dany blok zbudowany jest z pewnego grafu innych bloków, na przykład **_CopernicusState_**:

![CopernicusState detail](images/copernicus-state-detail.png)

Zadaniem _**CopernicusState**_ jest otrzymanie wiadomości wysłanej przez płytkę z portu szeregowego. Bloki analizują więc otrzymany bajt informacji, i w zależności od jego znaczenia przetwarzają go, a następnie przekazują końcową informację na odpowiednie wyjście.

Pierwsza funkcja przetwarza wiadomość z wejściowego ciągu bajtów na 1 bajt. Wynika to z tego, że węzeł odpowiedzialny za komunikację z portem szeregowym powinien być skonfigurowany aby przetwarzał otrzymane dane na wiadomości, z których każda posiada 1 bajt danych (zobacz [Instrukcję instalacji](Installation-guide.md)).

![Funkcja](images/function.png)

Switch po prostu rozdziela po zakresach określonych w specyfikacji protokołu komunikacyjnego, przekazując niezmieniony bajt na odpowiednie wyjście.

Funkcje końcowe przetwarzają zaś dany bajt na bardziej przyjazny format. Przykładowo, blok przed wyjściem 2 mapuje zakres wejściowy pozycji pokrętła [64, 127] na zakres [0, 100]:

![Range](images/range.png)