# EX3 Write a program to count the number of digits in an integer.
## DATE: 19-10-2026
## AIM:
To write a C program to implement Tower of Hanoi

## Algorithm
1. Check the base case: If n == 1, move disk 1 directly from Source to Destination, then stop.
2. Move top disks aside: Recursively move n - 1 disks from Source to Auxiliary, using Destination as the temporary rod.
3. Move the largest disk: Move the remaining single disk n directly from Source to Destination.
4. Move disks onto destination: Recursively move the n - 1 disks from Auxiliary to Destination, using Source as the temporary rod.
5. Finish: Repeat until all n disks reach Destination in valid size order

## Program:
```c
/*
Program to to count the number of digits in an integer
Developed by: SHARUKESH R
RegisterNumber:  212223220106
*/

import java.util.*;

public class Main {
    static int getMin(int[] arr, int i, int n) {
        if (i == n - 1) {
            return arr[i];
        }

    
        int minRest = getMin(arr, i + 1, n);
       
        return Math.min(arr[i], minRest);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }
        System.out.println(getMin(arr, 0, n));
    }
}


```

## Output:

<img width="543" height="180" alt="image" src="https://github.com/user-attachments/assets/11b58db0-6290-4cfd-b07a-55e3f45ecd1c" />


## Result:
Thus, the Java program to to count the number of digits in an integer is implemented successfully.
