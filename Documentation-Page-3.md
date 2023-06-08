# Documentation
## Location: [src/ExtractionUtil.cpp](https://github.com/NikiciaDev/Arduino-Calculator/blob/main/src/ExtractionUtil.cpp)
### Function: ```extractNumbersAndOperators(const String& equation, Vector<Number>& numbers, Vector<Operator>& operators)```

```cpp
// This function extracts the numbers and operators from an equation.
void extractNumbersAndOperators(const String& equation, Vector<Number>& numbers, Vector<Operator>& operators) {
  // Initialize the variables.
  short posInNum = 0, posInOp = 0;
  NumberBuilder numberBuilder;

  // Iterate over the characters in the equation.
  for (short s = 0; s <= equation.length(); s++) {
    const char c = equation[s];

    // If the character is the end of the equation, or if the character is not a digit or a decimal point, and the number builder has a number, then add the number to the numbers vector and clear the number builder.
    if (s == equation.length() + 1 || (!mu::isDigit(c) && c != '.' && numberBuilder.number.length() != 0)) {
      numbers.push_back(numberBuilder.buildNumber(posInNum));
      numberBuilder.clear();

      if (s < equation.length()) {
        // Create an Operator instance using the c variable and push it onto the operators vector,
        operators.push_back(Operator(c, Operator::evaluatePreference(c), posInOp));
        posInOp++;
      }

      posInNum++;
      continue;
    }

    // Otherwise, add the character to the number builder.
    numberBuilder.number += c;
  }
}
```