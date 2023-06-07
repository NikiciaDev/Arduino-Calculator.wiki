Welcome to the Arduino-Calculator wiki!

# Documentation: 
## Vector Library (https://github.com/janelia-arduino/Vector): 

```cpp
const short ELEMENT_COUNT_MAX = 10;
Number storageN[ELEMENT_COUNT_MAX];
Operator storageO[ELEMENT_COUNT_MAX];
Vector<Number>* numbers = new Vector<Number>(storageN);
Vector<Operator>* operators = new Vector<Operator>(storageO);
```