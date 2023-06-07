# Documentation:
## Location: [src/Caclculator.ino](src/Caclculator.ino)
### Function: ```char convertCharToValidChar(char& c)```

```cpp
char convertCharToValidChar(char& c) {
  // This function converts a character to a valid character and returns it.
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
