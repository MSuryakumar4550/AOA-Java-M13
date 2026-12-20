
# EX 3B – Rat in a Maze using Backtracking

## DATE:
20/12/2026

## AIM:
To write a Java program to determine whether a ball can reach the given destination in a maze. The ball can move in four directions (up, down, left, right) and continues rolling until it hits a wall. The problem is solved using the backtracking approach.

<img width="573" height="573" alt="image" src="https://github.com/user-attachments/assets/6de7219d-a33e-4b46-8b7f-ab29ff0b5a7c" />


## Algorithm
1. Read the maze dimensions, maze elements, starting position and destination position from the user.
2. Initialize a visited matrix to keep track of the positions where the ball has already stopped.
3. Starting from the given position, check whether the current position is the destination. If yes, return true.
4. Move the ball in all four directions. In each direction, continue rolling until a wall or boundary is reached, then recursively explore the stopping position if it has not been visited.
5. If any direction reaches the destination, return true. If all possible paths are explored without reaching it, return false.

## Program:
```java
/*
Program to solve Rat in a Maze using Backtracking
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    static int m, n;

    static int[] rowDir = {-1, 1, 0, 0};
    static int[] colDir = {0, 0, -1, 1};

    static boolean solveMaze(int[][] maze, boolean[][] visited,
                             int row, int col,
                             int destRow, int destCol) {

        // Check whether destination is reached
        if (row == destRow && col == destCol) {
            return true;
        }

        visited[row][col] = true;

        // Explore all four directions
        for (int d = 0; d < 4; d++) {

            int newRow = row;
            int newCol = col;

            // Roll until a wall or boundary is reached
            while (true) {
                int nextRow = newRow + rowDir[d];
                int nextCol = newCol + colDir[d];

                if (nextRow < 0 || nextRow >= m ||
                    nextCol < 0 || nextCol >= n ||
                    maze[nextRow][nextCol] == 1) {
                    break;
                }

                newRow = nextRow;
                newCol = nextCol;
            }

            // Explore the stopping position
            if (!visited[newRow][newCol]) {
                if (solveMaze(maze, visited, newRow, newCol,
                              destRow, destCol)) {
                    return true;
                }
            }
        }

        return false;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of rows: ");
        m = sc.nextInt();

        System.out.print("Enter number of columns: ");
        n = sc.nextInt();

        int[][] maze = new int[m][n];

        System.out.println("Enter maze elements (0 for empty, 1 for wall):");

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                maze[i][j] = sc.nextInt();
            }
        }

        System.out.print("Enter starting row and column: ");
        int startRow = sc.nextInt();
        int startCol = sc.nextInt();

        System.out.print("Enter destination row and column: ");
        int destRow = sc.nextInt();
        int destCol = sc.nextInt();

        if (startRow < 0 || startRow >= m ||
            startCol < 0 || startCol >= n ||
            destRow < 0 || destRow >= m ||
            destCol < 0 || destCol >= n ||
            maze[startRow][startCol] == 1 ||
            maze[destRow][destCol] == 1) {

            System.out.println("false");

        } else {

            boolean[][] visited = new boolean[m][n];

            boolean result = solveMaze(maze, visited,
                                       startRow, startCol,
                                       destRow, destCol);

            System.out.println("Can reach destination: " + result);
        }

        sc.close();
    }
}
```

## Output:
```text
Input:
Enter number of rows: 5
Enter number of columns: 5

Enter maze elements (0 for empty, 1 for wall):
0 0 1 0 0
0 0 0 0 0
0 0 0 1 0
1 1 0 1 1
0 0 0 0 0

Enter starting row and column: 0 4
Enter destination row and column: 4 4

Output:
Can reach destination: true
```

Another Example:
```text
Input:
Enter number of rows: 5
Enter number of columns: 5

Enter maze elements (0 for empty, 1 for wall):
0 0 1 0 0
0 0 0 0 0
0 0 0 1 0
1 1 0 1 1
0 0 0 0 0

Enter starting row and column: 0 4
Enter destination row and column: 3 2

Output:
Can reach destination: false
```

## Result:
The Java program was successfully executed using the backtracking approach to determine whether the ball can reach the destination, and the expected output was verified.
