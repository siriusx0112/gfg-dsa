## 01. Balanced Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/balanced-array07200720/1?source=explore)

### Problem Description

**Task:** Given an array arr[] of even size, find the minimum value that needs to be added to any one element so that the array becomes balanced. An array is considered balanced when the sum of elements in the left half is equal to the sum of elements in the right half.Examples :Input: arr = [1, 5, 3, 2]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Sum of first 3 elements is 1 + 2 + 1 = 4, Sum of last three elements is 2 + 1 + 3 = 6, To make the array balanced you can add 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-30 22:59:55
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    int minValueToBalance(vector<int> &arr) {
        // code here
        int mid = arr.size() / 2;
        int fsum = 0, lsum = 0;
        for(int i = 0; i < mid; i++){
            fsum += arr[i];
        }
        for(int i = mid; i <arr.size(); i++){
            lsum += arr[i];
        }
        int diff = lsum - fsum;
        if(diff >= 0){
            return diff;
        }
        else{
            return diff * -1;
        }
    }
};
```

*Generated on: 30/12/2026, 23:00:24*