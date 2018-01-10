# MODELLAZIONE GUARDAROBA PAX IKEA

## MODELLAZIONE DI UN PANNELLO DEL MOBILE
Per iniziare a modellare il pannello, sono partita  dalla realizzazione dei buchi (dove saranno inserite viti e spinotti).
Per realizzare il buco ho cominciato creando un CILINDRO di diametro 4 mm (il diametro cambia a seconda del diametro della vite che andrà inserita nel buco) e altezza zero.


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/1.JPG)


Successivamente, con EDITABLE POLY ho selezionato con EDGE i lati del cilindro e ho scalato, ingrandendo del 120%.
E così, una seconda volta, del 125%.


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/2.JPG)


Ho selezionato gli EDGE più esterni e con SHIFT+MUOVI ho allungato tutti i lati di 0,5 cm.


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/3.JPG)


Ho applicato il modificatore SHELL con valore 1 cm per dare al mio oggetto una terza dimensione.


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/4.JPG)


Successivamente ho ESTRUSO le FACCE attorno al mio cilindro di partenza.


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/5.JPG)


Ho poi eliminato 3 lati dal mio oggetto per poterli unire in seguito.
 

![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/6.JPG)


Dopo aver CLONATO l'oggetto appena creato, ho selezionato gli EDGE dei vari cloni e li ho uniti tramite il comando BRIDGE.


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/7.JPG)


Con il modificatore CLONE, ho clonato l'oggetto ottenuto con i bridge. In questo modo ho ricreato il pannello del mobile senza far aumentare il numero di vertici, facce ed edge in modo eccessivo (il file finale, con questo modificatore, peserà in KB- meno della metà di quello che peserebbe se usassi invece il comando ARRAY).


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/8.JPG)



## MODELLAZIONE DI UN RIPIANO
Per modellare il ripiano, ho usato essenzialmente gli stessi passaggi del pannello.

Ho creato il cilindro (con 8 lati, diametro 0,2 e altezza 0).

Ho allungato solo parte dei lati per poi copiare quanto ottenuto con SHIFT+MUOVI e RUOTARLO di 90°.


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/9.JPG)

![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/10.JPG)


Ho unito il primo elemento al secondo grazie al comando WELD fra i VERTICI dei due oggetti.


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/11.JPG)


In questo modo sono riuscita a realizzare i buchi del ripiano sia di lato che nella parte superiore.

Successivamente con il comando BRIDGE ho unito lo stesso oggetto clonato due volte.


![](https://github.com/NicoleBottazzini/labmod17_ex2/blob/master/img/tutorial/12.JPG)

