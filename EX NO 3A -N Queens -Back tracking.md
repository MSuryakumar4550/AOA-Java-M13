
# EX 3A – N Queens Problem using Backtracking Approach

## DATE:
20/12/2026

## AIM:
To write a Java program to solve the N Queens problem using the backtracking approach by placing N queens on an N × N chessboard such that no two queens attack each other.

https://private-user-images.githubusercontent.com/102199432/507979168-96aacb61-4f34-423f-b324-5e34454e42b8.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3Njg2MTEsIm5iZiI6MTc5Nzc2ODMxMSwicGF0aCI6Ii8xMDIxOTk0MzIvNTA3OTc5MTY4LTk2YWFjYjYxLTRmMzQtNDIzZi1iMzI0LTVlMzQ0NTRlNDJiOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxMjA1MTFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iODVlNGMwMmQ3OGNmMzA2ZjI1MjYxNmM1YmJjYjI0NjVmNGNjNDRmMzQyNTQ0NDQ4MzkyOGJmNzlmNGQ4NGQ5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.N3UvkBtoP08UmbZq2Ha0rA0QxM4pCED88AwL-LpeiEM

## Algorithm
1. Read the value of N from the user, where N must be between 1 and 4.
2. Initialize an N × N chessboard with all cells set to 0.
3. Place one queen in each row by checking whether the column and both diagonals are safe.
4. If a safe position is found, place the queen by marking the cell as 1 and recursively move to the next row.
5. If placing a queen is not possible, backtrack by removing the previously placed queen. If all queens are placed successfully, print the binary matrix; otherwise, print "Solution does not exist".

## Program:
```java
/*
Program to solve the N Queens Problem using Backtracking Approach
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    static boolean isSafe(int[][] board, int row, int col, int n) {

        // Check the same column
        for (int i = 0; i < row; i++) {
            if (board[i][col] == 1) {
                return false;
            }
        }

        // Check upper-left diagonal
        for (int i = row - 1, j = col - 1;
             i >= 0 && j >= 0; i--, j--) {

            if (board[i][j] == 1) {
                return false;
            }
        }

        // Check upper-right diagonal
        for (int i = row - 1, j = col + 1;
             i >= 0 && j < n; i--, j++) {

            if (board[i][j] == 1) {
                return false;
            }
        }

        return true;
    }

    static boolean solveNQueens(int[][] board, int row, int n) {

        // All queens are placed
        if (row == n) {
            return true;
        }

        // Try each column in the current row
        for (int col = 0; col < n; col++) {

            if (isSafe(board, row, col, n)) {

                board[row][col] = 1;

                if (solveNQueens(board, row + 1, n)) {
                    return true;
                }

                // Backtrack
                board[row][col] = 0;
            }
        }

        return false;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the value of N (1 to 4): ");
        int n = sc.nextInt();

        if (n < 1 || n > 4) {
            System.out.println("Invalid input");
            sc.close();
            return;
        }

        int[][] board = new int[n][n];

        if (solveNQueens(board, 0, n)) {

            System.out.println("Solution:");

            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    System.out.print(board[i][j] + " ");
                }
                System.out.println();
            }

        } else {
            System.out.println("Solution does not exist");
        }

        sc.close();
    }
}
```

## Output:
```text
Input:
Enter the value of N (1 to 4): 4

Output:
Solution:
0 1 0 0
0 0 0 1
1 0 0 0
0 0 1 0
```

Another Example:
```text
Input:
Enter the value of N (1 to 4): 3

Output:
Solution does not exist
```

## Result:
The Java program was successfully executed using the backtracking approach to solve the N Queens problem, and the expected output was verified.
