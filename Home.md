Welcome to the Arduino-Calculator wiki!

# Documentation: 
## Vector Library (https://github.com/janelia-arduino/Vector): 
A sequence container similar to the C++ [std::vector](http://www.cplusplus.com/reference/vector/vector/), but instead of allocating memory dynamically, this container points to an external, statically allocated c style array. The maximum size is fixed at compile time, but the size can change by pushing and popping elements from the vector. Static memory allocation is used to avoid dynamic allocation problems on very small embedded processors.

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

-----------------------------------------------------------------------------------------------------------------------------------------------------

## Keypad library (https://github.com/Chris--A/Keypad):
This library is used to digitally represent our Keypad and interact with it in ways such as getting pressed keys.