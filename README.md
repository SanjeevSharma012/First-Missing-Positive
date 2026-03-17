# First Missing Positive (LeetCode)

## 📌 Problem Statement
Given an unsorted integer array `nums`, return the **smallest missing positive integer**.

You must implement an algorithm that runs in **O(n) time** and uses **O(1) extra space**.

---

## 🧠 Approach (Cyclic Sort)

The idea is to place every number `x` at index `x - 1`.

For example:
- `1` should be at index `0`
- `2` should be at index `1`
- `3` should be at index `2`

We iterate through the array and swap elements to their correct positions.

After rearranging the array:
- The **first index `i` where `nums[i] != i + 1`** gives the missing number.

If all numbers are in correct positions, the answer is `n + 1`.

---

## ⚙️ Algorithm Steps

1. Iterate through the array.
2. For each element:
   - Ignore numbers `<= 0` or `> n`
   - Ignore if the number is already in the correct position.
3. Otherwise swap it with its correct position.
4. Traverse the array again:
   - If `nums[i] != i + 1`, return `i + 1`.
5. If no missing number is found, return `n + 1`.

---

## 💻 Java Implementation

```java
class Solution {
    public int firstMissingPositive(int[] nums) {
        int n = nums.length;
        int i = 0;

        while (i < n) {
            if (nums[i] <= 0 || nums[i] > n || nums[i] == i + 1 || nums[i] == nums[nums[i] - 1]) {
                i++;
            } else {
                swap(nums, i, nums[i] - 1);
            }
        }

        for (i = 0; i < n; i++) {
            if (nums[i] != i + 1) {
                return i + 1;
            }
        }

        return n + 1;
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
📊 Example
Input
nums = [3,4,-1,1]
After Rearranging
[1,-1,3,4]
Output
2
⏱ Complexity Analysis
Complexity	Value
Time	O(n)
Space	O(1)
🔑 Key Insight

The smallest missing positive integer must lie within the range:

1 → n + 1

Where n is the array length.

👨‍💻 Author

Sanjeev Sharma

Engineering Student

Aspiring Full Stack Developer
