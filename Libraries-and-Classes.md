Welcome to the Arduino-Calculator wiki!

# Documentation
## Libraries
### [Vector Library](https://github.com/janelia-arduino/Vector)
A sequence container similar to the C++ [std::vector](http://www.cplusplus.com/reference/vector/vector/), but instead of allocating memory dynamically, this container points to an external, statically allocated C style array. The maximum size is fixed at compile time, but the size can change by pushing and popping elements from the vector. Static memory allocation is used to avoid dynamic allocation problems on very small embedded processors.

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

### [Keypad library](https://github.com/Chris--A/Keypad)
This library is used to digitally represent our Keypad and interact with it in ways such as getting pressed keys.

```cpp
// This code declares two constants, rows and cols, which represent the number of rows and columns on the keypad.
const byte rows = 4;
const byte cols = 4;

// This code declares a 2D array named hexaKeys, which stores the characters that will be displayed on each key on the keypad.
char hexaKeys[rows][cols] = {
{'1','2','3','A'},
{'4','5','6','B'},
{'7','8','9','C'},
{'*','0','#','D'}
};

// This code declares two arrays named rowPins and colPins, which store the Arduino pins that are connected to the rows and columns of the keypad.
byte rowPins[rows] = {9, 8, 7, 6};
byte colPins[cols] = {5, 4, 3, 2};

// This code creates a Keypad object named pad.
// The Keypad object is initialized with the hexaKeys array, the rowPins array, the colPins array, the rows constant, and the cols constant.
Keypad pad = Keypad(makeKeymap(hexaKeys), rowPins, colPins, rows, cols);
```
The code above creates a Keypad object named pad. The Keypad object can be used to read input from a keypad. The keypad in this case has 4 rows and 4 columns, and each key on the keypad displays a different character. The Keypad object uses the rowPins and colPins arrays to determine which Arduino pins are connected to the rows and columns of the keypad. The Keypad object also uses the rows and cols constants to determine the size of the keypad.

## Classes
### [Number](src/Number.cpp)
This class is used to represent a number out the equation.

```cpp
#include "Number.h"

Number::Number() {
	value = -1; // Double representation of the number stored.
	position = -1; // Position in the Equation.
	used = false; // Gets set to true when its used by the solve() function.
}

Number::Number(double value, short position) : value(value), position(position), used(false) {}
```

### [Operator](src/Operator.cpp)
This class is used to represent an Operator out the equation.

```cpp
#include "Operator.h"

Operator::Operator() {
	sign = -1; // The symbol of the operator.
	preference = -1; // The preference of the operator (^ > * = / > + = -).
	position = -1; // The position of the operator in the equation.
}

Operator::Operator(char sign, short preference, short position) : sign(sign), preference(preference), position(position) {}

bool Operator::isValid(char sign) {
	return sign == '+' || sign == '-' || sign == '*' || sign == '/' || sign == '^';
}

// Returns the preference of the given operator symbol.
short Operator::evaluatePreference(char sign) {
	switch (sign) {
	default:
		return -1;
		break;
	case '+':
		return 0;
		break;
	case '-':
		return 0;
		break;
	case '*':
		return 1;
		break;
	case '/':
		return 1;
		break;
	case '^':
		return 2;
		break;
	}
}

// Uses the instances operator on two numbers and returns the result as a number instance.
Number Operator::operate(Number number1, Number number2) {
	Number numberOut;
	numberOut.position = number1.position;

	switch (this->sign) {
	case '+':
		numberOut.value = number1.value + number2.value;
		break;
	case '-':
		numberOut.value = number1.value - number2.value;
		break;
	case '*':
		numberOut.value = number1.value * number2.value;
		break;
	case '/':
		numberOut.value = number1.value / number2.value;
		break;
	case '^':
		numberOut.value = pow(number1.value, number2.value);
		break;
	}
	return numberOut;
}

// This function implements the < operator for use in code.
// It is used to sort the extracted operators out the equation.
// It is reversed to prevent having to reverse the sorted vector.
bool Operator::operator < (const Operator& _operator) {
	if (this->preference == _operator.preference) return this->position < _operator.position;
	return this->preference > _operator.preference;
}

// This function implements the > operator for use in code.
// It is used to sort the extracted operators out the equation.
// It is reversed to prevent having to reverse the sorted vector.
bool Operator::operator > (const Operator& _operator) {
	if (this->preference == _operator.preference) return this->position > _operator.position;
	return this->preference < _operator.preference;
}
```
                                                                                                                       [Next Page](https://github.com/NikiciaDev/Arduino-Calculator/wiki/Documentation-Page-1)