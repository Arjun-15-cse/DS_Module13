# EX 5 Find Floor of X in a Sorted Array.
## DATE: 16-10-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to find the floor of a given value `x` in a sorted array (the greatest element less than or equal to `x`, or `-1` if no such element exists) using binary search.

## Algorithm
1. Start the program and import `java.util.*`.
2. Read `n`, the number of elements in the array, using `Scanner`.
3. Create an integer array `arr` of size `n` and read its elements in sorted order.
4. Read the target value `x`.
5. Initialize `low = 0`, `high = n - 1`, and `ans = -1`.
6. While `low <= high`:
   - Compute `mid = low + (high - low) / 2`.
   - If `arr[mid] <= x`, set `ans = arr[mid]` and move `low = mid + 1` to search for a potentially larger valid floor.
   - Else, set `high = mid - 1`.
7. Print `ans` and stop the program.

## Program:
```java
/*
Program to find the floor of X in a sorted array
*/
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        int[] arr = new int[n];
        for (int i = 0; i < n; i++) {
            arr[i] = in.nextInt();
        }
        int x = in.nextInt();
        int low = 0;
        int high = n - 1;
        int ans = -1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] <= x) {
                ans = arr[mid];
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }
        System.out.println(ans);
    }
}
```
## output:

<img width="976" height="353" alt="image" src="https://github.com/user-attachments/assets/ce2c605a-1cfb-4814-b967-9a399ce6eb63" />

## result:
Thus, the Java program to find the floor of X in a sorted array is implemented successfully.
