
# EX 3C – Tug of War Problem using Backtracking

## DATE:
20/12/2026

## AIM:
To write a Java program to determine whether a given integer array can be partitioned into two subsets such that the sum of elements in both subsets is equal, using the backtracking approach.

## Algorithm
1. Read the number of elements and the array elements from the user.
2. Calculate the total sum of all array elements.
3. If the total sum is odd, print false because equal partitioning is not possible.
4. Find a subset whose sum is equal to half of the total sum using backtracking. At each step, either include or exclude the current element.
5. If the required sum is obtained, print true; otherwise, print false.

## Program:
```java
/*
Program to solve the Tug of War Problem using Backtracking
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    static boolean findPartition(int[] nums, int index, int target) {

        // Required sum is achieved
        if (target == 0) {
            return true;
        }

        // No more elements or target becomes negative
        if (index == nums.length || target < 0) {
            return false;
        }

        // Include the current element
        if (findPartition(nums, index + 1,
                          target - nums[index])) {
            return true;
        }

        // Exclude the current element
        return findPartition(nums, index + 1, target);
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the number of elements: ");
        int n = sc.nextInt();

        int[] nums = new int[n];
        int totalSum = 0;

        System.out.println("Enter the elements of the array:");

        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
            totalSum += nums[i];
        }

        if (totalSum % 2 != 0) {
            System.out.println("false");
        } else {

            int target = totalSum / 2;

            boolean result = findPartition(nums, 0, target);

            System.out.println(result);
        }

        sc.close();
    }
}
```

## Output:
```text
Input:
Enter the number of elements: 4
Enter the elements of the array:
1 5 11 5

Output:
true
```

Another Example:
```text
Input:
Enter the number of elements: 4
Enter the elements of the array:
1 2 3 5

Output:
false
```

## Result:
The Java program was successfully executed using the backtracking approach to determine whether the given array can be partitioned into two subsets with equal sums, and the expected output was verified.
