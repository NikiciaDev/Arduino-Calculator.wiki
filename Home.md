Welcome to the Arduino-Calculator wiki!

### Documentation: 
Vector Library (https://github.com/janelia-arduino/Vector): 

Wir benutzen diese library um den Umgang mit Arrays ansichtlicher zu machen. Der Name kann an std::vector erinnern aber abseits von Funktions namen sind sie unterschiedlich indem diese library memory nicht dynamically allocated sondern zu einem statisch allocated Array zeigt. 

Dies bedeuted das der Vector nicht resizebar ist aber dafür probleme mit Dynamischer allocation die bei sehr kleinen Prozesoren auftreten können verhindert. 

 

------------------------------------------------------------------------------ 

const short ELEMENT_COUNT_MAX = 10;   //Die Größe des unterliegenden Arrays 

Number storageN[ELEMENT_COUNT_MAX];   //Der Array für unsere Numern 

Operator storageO[ELEMENT_COUNT_MAX]; //Der Array für unsere Operatoren 

 

//Hier initialisieren wir unseren Numern Vector und geben den Numern Array an 

Vector<Number>* numbers = new Vector<Number>(storageN);  

 

//Hier initialisieren wir unseren Operatoren Vector und geben den Operator //Array an 

Vector<Operator>* operators = new Vector<Operator>(storageO); 

 

------------------------------------------------------------------------------ 

 

 

Keypad Library (https://github.com/Chris--A/Keypad): 

Wir benutzen diese library um die gedrückten Tasten vom Keypad abzulesen. 

 

------------------------------------------------------------------------------ 

const byte rows = 4; //Die Anzahl von Reihen 

const byte cols = 4; //Die Anzahl von Säulen 

  

char hexaKeys[rows][cols] = { //Eine Matrix (2 Dimensionaler Array) 

{'1','2','3','A'},            //die Unser Keypad repräsentiert 

{'4','5','6','B'}, 

{'7','8','9','C'}, 

{'*','0','#','D'} 

}; 

  

//Die Arrays rowPins und colPins geben die Arduino-Pins an, die an die Reihen //und Spalten des Tastenfelds angeschlossen sind. 

byte rowPins[rows] = {9, 8, 7, 6}; 

byte colPins[cols] = {5, 4, 3, 2}; 

  

//Hier erstellen wir eine instance der Keypad class damit wir auf ihre //Funktionen zugreifen können 

Keypad pad = Keypad(makeKeymap(hexaKeys), rowPins, colPins, rows, cols); 

 

------------------------------------------------------------------------------ 