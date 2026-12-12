# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
#include <stdio.h>

int main() {
    // 1. Integer Literals
    int decimalLit = 42;          // Base 10 (standard)
    int octalLit = 052;           // Base 8 (starts with 0) -> equals 42 in decimal
    int hexLit = 0x2A;            // Base 16 (starts with 0x) -> equals 42 in decimal
    unsigned int unsignedLit = 100U; // 'U' suffix for unsigned
    long longLit = 100000L;       // 'L' suffix for long

    printf("--- Integer Literals ---\n");
    printf("Decimal: %d\n", decimalLit);
    printf("Octal (052 in decimal): %d\n", octalLit);
    printf("Hexadecimal (0x2A in decimal): %d\n", hexLit);
    printf("Unsigned: %u\n", unsignedLit);
    printf("Long: %ld\n\n", longLit);

    // 2. Floating-Point Literals
    double standardFloat = 3.14159;   // Default is double precision
    float singleFloat = 2.718f;       // 'f' suffix for single-precision float
    double scientificLit = 1.5e4;     // Scientific notation (1.5 * 10^4 = 15000.0)

    printf("--- Floating-Point Literals ---\n");
    printf("Double (default): %lf\n", standardFloat);
    printf("Float (with 'f' suffix): %.3f\n", singleFloat);
    printf("Scientific notation (1.5e4): %.1lf\n\n", scientificLit);

    // 3. Character Literals (enclosed in single quotes)
    char letterLit = 'A';             // Standard character
    char digitLit = '7';              // Digit as a character (ASCII 55)
    char newlineLit = '\n';           // Escape sequence for newline
    char tabLit = '\t';               // Escape sequence for horizontal tab

    printf("--- Character Literals ---\n");
    printf("Letter: %c (ASCII: %d)\n", letterLit, letterLit);
    printf("Digit char: %c (ASCII: %d)\n", digitLit, digitLit);
    printf("Tab escape sequence:%cIndented text%c", tabLit, newlineLit);
    printf("\n");

    // 4. String Literals (enclosed in double quotes, automatically null-terminated '\0')
    char greeting[] = "Hello, World!";
    const char *multiPart = "Adjacent string literals "
                            "are automatically concatenated by the compiler.";

    printf("--- String Literals ---\n");
    printf("Greeting: %s\n", greeting);
    printf("Concatenated: %s\n", multiPart);
    printf("String with quotes: \"C Programming\"\n");

    return 0;
}

# Output:


<img width="428" height="457" alt="image" src="https://github.com/user-attachments/assets/ff16cc59-1c2b-4a24-9294-91056308ab8b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:

#include <stdio.h>

// 1. Macro constant (processed by the preprocessor before compilation)
#define PI 3.14159

int main() {
    // 2. Constant variable (allocated in memory with a type, read-only at runtime)
    const double radius = 5.0;

    // Display both constant values
    printf("Macro constant PI: %.5f\n", PI);
    printf("Constant variable radius: %.2f\n", radius);

    // Use both in a calculation
    double area = PI * radius * radius;
    printf("Area of circle: %.4f\n", area);

    // Note: Attempting to modify either PI or radius will cause a compiler error.
    // radius = 10.0; // Error: assignment of read-only variable 'radius'

    return 0;
}


    
# Output:
<img width="410" height="232" alt="image" src="https://github.com/user-attachments/assets/309c2ae6-ef84-490f-a59e-26146831d617" />


# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:

#include <stdio.h>

int main() {
    // 1. Integer type (whole numbers)
    int age = 25;

    // 2. Single-precision floating-point type (decimal numbers, ~6-7 digits precision)
    float temperature = 36.6f;

    // 3. Double-precision floating-point type (decimal numbers, ~15 digits precision)
    double pi = 3.14159265358979;

    // 4. Character type (single character stored as its ASCII integer value)
    char grade = 'A';

    // Display values using corresponding format specifiers
    printf("--- Data Type Values ---\n");
    printf("int (age): %d\n", age);
    printf("float (temperature): %.2f\n", temperature);
    printf("double (pi): %.10lf\n", pi);
    printf("char (grade): %c (ASCII value: %d)\n\n", grade, grade);

    // Display memory size of each data type in bytes
    printf("--- Memory Sizes ---\n");
    printf("Size of int: %zu bytes\n", sizeof(int));
    printf("Size of float: %zu bytes\n", sizeof(float));
    printf("Size of double: %zu bytes\n", sizeof(double));
    printf("Size of char: %zu byte\n", sizeof(char));

    return 0;
}
# Output:

<img width="428" height="457" alt="image" src="https://github.com/user-attachments/assets/099f1512-ed7b-4caa-8d60-885d90753dcf" />

# Result: 

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:

#include <stdio.h>

int main() {
    int a, b;

    // Input two integers from the user
    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    // Arithmetic Operations
    printf("\n--- Arithmetic Operations ---\n");
    printf("Addition (%d + %d)       = %d\n", a, b, a + b);
    printf("Subtraction (%d - %d)    = %d\n", a, b, a - b);
    printf("Multiplication (%d * %d) = %d\n", a, b, a * b);

    if (b != 0) {
        printf("Division (%d / %d)       = %d\n", a, b, a / b);
        printf("Remainder (%d %% %d)      = %d\n", a, b, a % b);
    } else {
        printf("Division and Remainder  = Undefined (division by zero)\n");
    }

    // Bitwise Operations
    printf("\n--- Bitwise Operations ---\n");
    printf("Bitwise AND (%d & %d)          = %d\n", a, b, a & b);
    printf("Bitwise OR (%d | %d)           = %d\n", a, b, a | b);
    printf("Bitwise XOR (%d ^ %d)          = %d\n", a, b, a ^ b);
    printf("Left Shift (%d << 1)          = %d\n", a, a << 1);
    printf("Right Shift (%d >> 1)         = %d\n", a, a >> 1);
    printf("Bitwise NOT (~%d)             = %d\n", a, ~a);
    printf("Bitwise NOT (~%d)             = %d\n", b, ~b);

    return 0;
}
# Output:
<img width="287" height="320" alt="image" src="https://github.com/user-attachments/assets/cb783bce-9973-4722-bbf9-ce6a5636764c" />



# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main() {
    char ch;

    // Read a single character from the user
    printf("Enter a character: ");
    scanf(" %c", &ch);

    // Evaluate character category using nested ternary operators
    printf("'%c' is a %s.\n", ch,
           (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
            ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U')
               ? "Vowel"
               : ((ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z'))
                     ? "Consonant"
                     : (ch >= '0' && ch <= '9')
                           ? "Digit"
                           : "Special Symbol");

    return 0;
}

# Output:

<img width="183" height="63" alt="image" src="https://github.com/user-attachments/assets/c0e0c2e5-80a5-4029-935b-68342cfeb15b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


