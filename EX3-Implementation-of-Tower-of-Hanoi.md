# EX 3 Find the maximum element in an array.
## DATE: 13-10-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to find the maximum element in an array.

## Algorithm
1. Start the program and import `Scanner`.
2. Read `n`, the number of elements in the array.
3. Initialize `max` to `Integer.MIN_VALUE`.
4. Loop `n` times, reading each integer `num`, and update `max = num` if `num > max`.
5. Print `"Maximum element: " + max` and stop.

## Program:
```java
/*
Program to find the maximum element in an array
*/
import java.util.Scanner;

public class MaxElement {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        //write your code here
        int max = Integer.MIN_VALUE;
        for (int i = 0; i < n; i++) {
            int num = sc.nextInt();
            if (num > max) {
                max = num;
            }
        }
        System.out.println("Maximum element: " + max);
    }
}
```
##Output:

<img width="961" height="540" alt="image" src="https://github.com/user-attachments/assets/46f44cb9-f239-45c5-869a-8b7bc898b706" />

## Result:
Thus, the Java program to find the maximum element in an array is implemented successfully.
