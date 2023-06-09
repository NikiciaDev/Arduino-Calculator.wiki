# Documentation
## Location: [src/Caclculator.ino](https://github.com/NikiciaDev/Arduino-Calculator/blob/main/src/Caclculator.ino)
### Function: ```char convertCharToValidChar(char& c)```
This function converts a character to a valid character and returns it.

```cpp
char convertCharToValidChar(char& c) {
  // A valid character is a digit, a period, a plus sign, a minus sign, a star, a forward slash, or a caret.
  if(isDigit(c)) return c;
  switch(c) {
    default:
      c = 'E';
    break;
    case 'D':
      c = '.';
    break;
    case 'A':
      c = '+';
    break;
    case 'B':
      c = '-';
    break;
    case '*':
    break;
    case '#':
      c = '/';
    break;
    case 'C':
      c = '^';
    break;
  }
  return c;
}
```

### Function: ```void setup()```
The setup() function is called once, when the Arduino starts up. This function is used to initialize the Arduino and its components. In this example, the setup() function initializes the serial communication at 9600 baud rate. This means that the Arduino can communicate with other devices, such as a computer, at a rate of 9600 bits per second.

```cpp
// This function is called once, when the Arduino starts up.
void setup() {
  // Initialize the serial communication at 9600 baud rate.
  Serial.begin(9600);
}
```

### Function: ```void loop()```
This function is the main loop of the programm.

```cpp
// Create a string to store the equation.
String equation = "";
// Create a flag to keep track if the last charachter was a dot (wld = was last dot).
bool wld = false;

// This function is called repeatedly, as long as the Arduino is powered on.
void loop() {
  // Get a character from the keypad.
  char c = pad.getKey();

  // If the character is a 'D', and the previous character was a decimal point, then delete the last character from the equation.
  if(c == 'D' && wld) {
  equation.remove(equation.length() - 1);
  // Verify the validity of the equation.
  if(mu::verifyEquationValidity(equation)) {
    // Extract the numbers and operators from the equation.
    eu::extractNumbersAndOperators(equation, *numbers, *operators);

    // If there is only one number in the equation, then the equation is invalid.
    if(numbers->size() == 1) {
      goto Invalid;
    }

    // Solve the equation.
    String result(mu::solve(*numbers, *operators).value, 5);

    // Print the equation and the result.
    Serial.print(equation + " = "); Serial.println(result);

    // Clear the numbers and operators vectors.
    numbers->clear();
    operators->clear();

    // Clear the equation string.
    equation = "";
  }else {
    Invalid:
    // The equation is invalid, so print an error message.
    Serial.println("Equation not valid!");

    // Clear the equation string.
    equation = "";
  }

  // Set the skip flag to true so that the next character is not processed.
  skip = true;

  // If the skip flag is false, then process the character.
  if(!skip){
    // Convert the character to a valid character.
    char validChar = convertCharToValidChar(c);
    // If the character is a valid character, then append it to the equation string.
    if(validChar != 'E') {
    equation += validChar;

    // Print the equation string.
    Serial.println(equation);

    // Set the wld flag to true if the character is a decimal point.
    wld = (c == '.');
  }
}
```
[Next Page](https://github.com/NikiciaDev/Arduino-Calculator/wiki/Documentation-Page-2)