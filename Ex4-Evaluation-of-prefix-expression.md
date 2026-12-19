# EX 4 Polynomial Representation and Reverse Printing.
## DATE: 31-10-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to read a polynomial's degree and coefficients (from degree `0` to `n`) and print the polynomial in descending order of degree.

## Algorithm
1. Start the program and import `java.util.*`.
2. Read the degree `n` of the polynomial using `Scanner`.
3. Allocate an integer array `a` of size `n + 1` to store coefficients from degree `0` to `n`.
4. Loop `i` from `0` to `n` and read each coefficient `a[i]`.
5. Loop `i` from `n` down to `0`, printing `a[i] + "x^" + i`, followed by `" + "` whenever `i > 0`.
6. Close the `Scanner` and stop the program.

## Program:
```java
/*
Program to represent and print a polynomial in reverse (descending) degree order
*/
import java.util.*;

class prog {
    public static void main(String[] args) {
        Scanner s = new Scanner(System.in);
        int n = s.nextInt();
        int[] a = new int[n + 1];
        for (int i = 0; i <= n; i++) {
            a[i] = s.nextInt();
        }
        for (int i = n; i >= 0; i--) {
            System.out.print(a[i] + "x^" + i);
            if (i > 0) {
                System.out.print(" + ");
            }
        }
        s.close();
    }
}
```
## output:

<img width="969" height="323" alt="image" src="https://github.com/user-attachments/assets/b1f82bea-9a47-48a3-8353-e4583d7bdc9b" />

## result:
Thus, the Java program to represent a polynomial and print it in reverse degree order is implemented successfully.
