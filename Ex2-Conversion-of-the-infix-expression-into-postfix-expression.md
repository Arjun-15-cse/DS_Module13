# EX 2 Count binary strings of length n without consecutive 1s.
## DATE: 31-10-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to count binary strings of length n without consecutive 1s using recursion.

## Algorithm
1. Start the program and import the `Scanner` class to read user input.
2. Define a recursive function `countBinaryStrings(int n)` to count valid binary strings of length `n`.
3. Set the base cases: if `n == 1`, return `2`; if `n == 2`, return `3`.
4. Recursively return `countBinaryStrings(n - 1) + countBinaryStrings(n - 2)`.
5. In the `main` method, read integer `n`. If `n < 1`, print `"Length must be at least 1."`; otherwise, compute and display `"Number of binary strings of length " + n + " without consecutive 1s: " + result`.
6. Close the `Scanner` and stop the program.

## Program:
```java
/*
Program to count binary strings of length n without consecutive 1s.
*/
import java.util.Scanner;

public class BinaryStrings {
    // Recursive function to count valid binary strings of length n
    public static int countBinaryStrings(int n) {
        if (n == 1) {
            return 2;
        }
        if (n == 2) {
            return 3;
        }
        return countBinaryStrings(n - 1) + countBinaryStrings(n - 2);
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // User input
        int n = scanner.nextInt();

        if (n < 1) {
            System.out.println("Length must be at least 1.");
        } else {
            int result = countBinaryStrings(n);
            System.out.println("Number of binary strings of length " + n + " without consecutive 1s: " + result);
        }

        scanner.close();
    }
}
```
## output:

<img width="986" height="313" alt="image" src="https://github.com/user-attachments/assets/0e5b012d-cd1b-409f-bffd-ce7ecfa51ebc" />

## result:
Thus, the Java program to count binary strings of length n without consecutive 1s is implemented successfully.
