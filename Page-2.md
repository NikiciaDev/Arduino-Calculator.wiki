# Documentation:
## Location: [src/Caclculator.ino](src/Caclculator.ino)
### Function: ```char convertCharToValidChar(char& c)```
```cpp
char convertCharToValidChar(char& c) {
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
