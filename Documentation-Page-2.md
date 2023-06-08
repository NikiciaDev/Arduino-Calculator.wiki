# Documentation
## Location: [src/MathUtil.cpp](https://github.com/NikiciaDev/Arduino-Calculator/blob/main/src/MathUtil.cpp)
### Function: ```bool verifyEquationValidity(String& equation)```

```cpp
// This function verifies the validity of an equation.
// It returns false when not, otherwise true.
bool verifyEquationValidity(String& equation) {
  // An equation is valid if it contains only digits, decimal points and operators.

  // Initialize the flags.
  bool inNumber = mu::isDigit(*equation.begin()) || *equation.begin() == '-';
  bool hadDot = false, wasLastDot = false, expectingDigit = false, wasDivision = false;

  // Check if the last character in the equation is a digit if not it returns false.
  if (!isDigit(*(equation.end() - 1))) return false;

  // Iterate over the characters in the equation.
  for (char c : equation) {
    // If the character is a decimal point and the previous character is not a digit, then the equation is invalid.
    if (c == '.' && !inNumber) return false;

    // If the character is a digit, then set the inNumber flag to true and reset the expectingDigit flag.
    if (isDigit(c)) {
      if (wasDivision && c == '0') return false;
      wasDivision = false;
      wasLastDot = false;
      inNumber = true;
      expectingDigit = false;
      continue;
    } else if(!expectingDigit) {
      // If the character is a decimal point and the hadDot flag is not set, then set the hadDot flag to true.
      if (c == '.') {
        wasLastDot = true;
        if (!hadDot) {
          hadDot = true;
          continue;
        }
      } else if (Operator::isValid(c) && inNumber) {
        // If the character is an operator and the previous character is a digit, then reset the inNumber flag.
        wasDivision = c == '/';
        inNumber = false;
        wasLastDot = false;
        hadDot = false;
        continue;
      }
      // If the character is a minus sign, then set the expectingDigit flag to true and reset the inNumber flag.
      if (c == '-') {
        expectingDigit = true;
        inNumber = false;
        continue;
      }
    }

    // If the character is not a valid character, then the equation is invalid.
    return false;
  }

  // The equation is valid if the loop terminates without returning false.
  return true;
}
```

### Function: ```Number solve(Vector<Number>& numbers, Vector<Operator>& operators)```

```cpp
// This function solves an equation represented by a list of numbers and operators.
Number solve(Vector<Number>& numbers, Vector<Operator>& operators) {
  // Sort the operators by precedence/priority.
  for (int i = 0; i < operators.size(); i++) {
    for (int j = i; j < operators.size(); j++) {
      if (operators[i] > operators[j]) {
        // Swap the operators.
        Operator o = operators[i];
        operators[i] = operators[j];
        operators[j] = o;
      }
    }
  }

  // Iterate over the operators.
  for (Operator o : operators) {
    // Get the two numbers that will be operated on.
    short nextDown = findNextNonUsedDown(numbers, o.position), nextUp = findNextNonUsedUp(numbers, o.position + 1);
    Number n = o.operate(numbers[nextDown], numbers[nextUp]);

    // Replace the left number with the result.
    numbers[nextDown] = n;
    // Set the right numbers used flag to true.
    numbers[nextUp].used = true;
  }

  // Return the result.
  return numbers[0];
}
```
[Next Page](https://github.com/NikiciaDev/Arduino-Calculator/wiki/Documentation-Page-3)