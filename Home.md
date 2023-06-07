Welcome to the Arduino-Calculator wiki!

# Documentation: 
## Vector Library (https://github.com/janelia-arduino/Vector): 

```cpp
// This code declares a constant named ELEMENT_COUNT_MAX with the value 10.
const short ELEMENT_COUNT_MAX = 10;

// This code declares two arrays, one for numbers and one for operators.
// The arrays are each sized to ELEMENT_COUNT_MAX.
Number storageN[ELEMENT_COUNT_MAX];
Operator storageO[ELEMENT_COUNT_MAX];

// This code creates two Vector objects, one for numbers and one for operators.
// The Vector objects are initialized with the arrays storageN and storageO.
Vector<Number>* numbers = new Vector<Number>(storageN);
Vector<Operator>* operators = new Vector<Operator>(storageO);
```