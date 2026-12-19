# EX 1 Count Integers Without Consecutive Ones in Binary Representation.
## DATE: 13-10-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to count the number of integers in the range [0, n] whose binary representations do not contain consecutive ones using recursion.

## Algorithm
1. Start the program and import the `Scanner` class to read user input.
2. Define a recursive function `rec(int n, int prev)` where `n` is the remaining length and `prev` is the previously placed bit (`0` or `1`).
3. Set the base case: if `n == 0`, return `1`.
4. Recursively count valid sequences by placing `0` (`rec(n - 1, 0)`). If `prev == 0`, also add the count from placing `1` (`rec(n - 1, 1)`).
5. In the `main` method, read integer `n`, compute and print `rec(n - 1, 0) + rec(n - 1, 1)`, and stop the program.

## Program:
```java
/*
Program to count the number of integers without consecutive ones in binary representation
*/
import java.util.Scanner;

public class prog {
    static int rec(int n, int prev) {
        if (n == 0) return 1;
        int count = rec(n - 1, 0);
        if (prev == 0) count += rec(n - 1, 1);
        return count;
    }

    public static void main(String[] args) {
        int n = new Scanner(System.in).nextInt();
        System.out.println(rec(n - 1, 0) + rec(n - 1, 1));
    }
}
```
## output:

<img width="971" height="306" alt="image" src="https://github.com/user-attachments/assets/99581d69-ed1c-4e16-826f-e70941644347" />

## result:

Thus, the Java program to count the number of integers without consecutive ones in binary representation is implemented successfully.
