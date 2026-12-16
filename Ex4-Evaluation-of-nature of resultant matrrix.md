# Ex4 You are given a Java program that performs matrix addition. If Matrix A has all odd numbers and Matrix B has all even numbers of the same dimension, what will be the nature (even/odd/mixed) of the resulting matrix?
## DATE: 21-10-2026
## AIM:
To write a java function to evaluate weather the given Matrix A has all odd numbers and Matrix B has all even numbers of the same dimension and find the nature of resultant matrrix.

## Algorithm
1. Start the program.
2. Declare two 2D arrays, A and B, of the same size.
3. Initialize Matrix A with all odd numbers and Matrix B with all even numbers.
4. Create another 2D array C to store the sum of corresponding elements of A and B.
5. For each element position (i, j): Compute C[i][j] = A[i][j] + B[i][j].   

## Program:
```c
/*
Program to ind the nature of resultant matrrix.
Developed by: SHARUKESH R
RegisterNumber:  212223220106
*/

import java.util.*;

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        int r = sc.nextInt(), c = sc.nextInt();
        int[][] mat1 = new int[r][c];
        int[][] mat2 = new int[r][c];
        
        int[][] res = new int[r][c];
        
        for(int i=0; i<r; i++){
            for(int j=0; j<c; j++)
                mat1[i][j] = sc.nextInt();
        }
        
        for(int i=0; i<r; i++)
            for(int j=0; j<c; j++)
                mat2[i][j] = sc.nextInt();
        
        boolean allOdd = true, allEven = true;
        
        for(int i=0; i<r; i++){
            for(int j=0; j<c; j++){
                res[i][j] = mat1[i][j] + mat2[i][j];
                
                if(res[i][j]%2==0)
                    allOdd = false;
                else
                    allEven = false;
                    
                System.out.print(res[i][j] +" ");
            }
            System.out.println();
        }
    }
}

```

## Output:

<img width="832" height="763" alt="image" src="https://github.com/user-attachments/assets/f165ad57-f5d2-4d8d-a621-cc46a85099d2" />


## Result:
Thus, the java program to evaluate weather the given Matrix A has all odd numbers and Matrix B has all even numbers of the same dimension and find the nature of resultant matrrix is implemented successfully.
