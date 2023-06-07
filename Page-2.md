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

### Function: ```void setup()```
The setup() function is called once, when the Arduino starts up. This function is used to initialize the Arduino and its components. In this example, the setup() function initializes the serial communication at 9600 baud rate. This means that the Arduino can communicate with other devices, such as a computer, at a rate of 9600 bits per second.

```cpp
void setup() {
  // This function is called once, when the Arduino starts up.

  // Initialize the serial communication at 9600 baud rate.
  Serial.begin(9600);
}
```
