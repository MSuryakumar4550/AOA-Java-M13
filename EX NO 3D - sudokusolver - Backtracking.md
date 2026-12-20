
# EX 3D – Sudoku Solver using Backtracking

## DATE:
20/12/2026

## AIM:
To write a Java program to solve a Sudoku puzzle by filling the empty cells using the backtracking approach. Each row, column, and 3 × 3 subgrid must contain the digits from 1 to 9 without repetition.

<img width="357" height="322" alt="image" src="https://github.com/user-attachments/assets/9c9e2b66-46c7-4cc7-9dae-53b1cf193eac" />


## Algorithm
1. Read the 9 × 9 Sudoku puzzle from the user, where 0 represents an empty cell.
2. Find an empty cell in the Sudoku board.
3. Try placing numbers from 1 to 9 in the empty cell and check whether the number is valid in its row, column, and 3 × 3 subgrid.
4. If a number is valid, place it and recursively solve the remaining puzzle. If it leads to an incorrect solution, backtrack by resetting the cell to 0.
5. Repeat until all cells are filled. Print the solved Sudoku board if a solution exists; otherwise, print "No solution exists".

## Program:
```java
/*
Program to solve Sudoku using Backtracking
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    static boolean isSafe(int[][] board, int row,
                          int col, int num) {

        // Check row and column
        for (int i = 0; i < 9; i++) {
            if (board[row][i] == num ||
                board[i][col] == num) {
                return false;
            }
        }

        // Check 3 x 3 subgrid
        int startRow = row - row % 3;
        int startCol = col - col % 3;

        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (board[startRow + i][startCol + j] == num) {
                    return false;
                }
            }
        }

        return true;
    }

    static boolean solveSudoku(int[][] board) {

        // Find an empty cell
        for (int row = 0; row < 9; row++) {
            for (int col = 0; col < 9; col++) {

                if (board[row][col] == 0) {

                    // Try numbers from 1 to 9
                    for (int num = 1; num <= 9; num++) {

                        if (isSafe(board, row, col, num)) {

                            board[row][col] = num;

                            if (solveSudoku(board)) {
                                return true;
                            }

                            // Backtracking
                            board[row][col] = 0;
                        }
                    }

                    return false;
                }
            }
        }

        // No empty cells remain
        return true;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int[][] board = new int[9][9];

        System.out.println("Enter the Sudoku puzzle (use 0 for empty cells):");

        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                board[i][j] = sc.nextInt();
            }
        }

        if (solveSudoku(board)) {

            System.out.println("Solved Sudoku:");

            for (int i = 0; i < 9; i++) {
                for (int j = 0; j < 9; j++) {
                    System.out.print(board[i][j] + " ");
                }
                System.out.println();
            }

        } else {
            System.out.println("No solution exists");
        }

        sc.close();
    }
}
```

## Output:
```text
Input:
Enter the Sudoku puzzle (use 0 for empty cells):
5 3 0 0 7 0 0 0 0
6 0 0 1 9 5 0 0 0
0 9 8 0 0 0 0 6 0
8 0 0 0 6 0 0 0 3
4 0 0 8 0 3 0 0 1
7 0 0 0 2 0 0 0 6
0 6 0 0 0 0 2 8 0
0 0 0 4 1 9 0 0 5
0 0 0 0 8 0 0 7 9

Output:
Solved Sudoku:
5 3 4 6 7 8 9 1 2
6 7 2 1 9 5 3 4 8
1 9 8 3 4 2 5 6 7
8 5 9 7 6 1 4 2 3
4 2 6 8 5 3 7 9 1
7 1 3 9 2 4 8 5 6
9 6 1 5 3 7 2 8 4
2 8 7 4 1 9 6 3 5
3 4 5 2 8 6 1 7 9
```

## Result:
The Java program was successfully executed using the backtracking approach to solve the Sudoku puzzle, and the expected output was verified.
