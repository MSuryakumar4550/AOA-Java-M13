
# EX 3E – Generate Permutations using Backtracking Approach

## DATE:
20/12/2026

## AIM:
To write a Java program to generate all possible permutations of an array containing distinct integers using the backtracking approach.

## Algorithm
1. Read the number of elements and the array elements from the user.
2. Initialize a boolean array to keep track of the elements that have already been used.
3. Start generating permutations by selecting an unused element and adding it to the current permutation.
4. Recursively select the remaining unused elements until the permutation contains all the elements.
5. When the permutation is complete, print it and backtrack by removing the last selected element to explore other possible permutations.

## Program:
```java
/*
Program to generate all permutations using Backtracking Approach
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;
import java.util.ArrayList;

public class Main {

    static void generatePermutations(int[] nums,
                                     boolean[] used,
                                     ArrayList<Integer> current) {

        // If permutation is complete, print it
        if (current.size() == nums.length) {
            System.out.println(current);
            return;
        }

        // Try each unused element
        for (int i = 0; i < nums.length; i++) {

            if (!used[i]) {

                // Choose the element
                used[i] = true;
                current.add(nums[i]);

                // Generate remaining permutations
                generatePermutations(nums, used, current);

                // Backtrack
                current.remove(current.size() - 1);
                used[i] = false;
            }
        }
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the number of elements: ");
        int n = sc.nextInt();

        int[] nums = new int[n];

        System.out.println("Enter the array elements:");

        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }

        boolean[] used = new boolean[n];

        ArrayList<Integer> current = new ArrayList<>();

        System.out.println("All possible permutations:");

        generatePermutations(nums, used, current);

        sc.close();
    }
}
```

## Output:
```text
Input:
Enter the number of elements: 3
Enter the array elements:
1 2 3

Output:
All possible permutations:
[1, 2, 3]
[1, 3, 2]
[2, 1, 3]
[2, 3, 1]
[3, 1, 2]
[3, 2, 1]
```

## Result:
The Java program was successfully executed using the backtracking approach to generate all possible permutations of the given array, and the expected output was verified.
