## 01. Alternates in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-alternate-elements-of-an-array/1?source=explore)

### Problem Description

**Task:** You are given an array arr[], the task is to return a list elements of arr in alternate order (starting from index 0).Examples:Input: arr[] = [1, 2, 3, 4]Output: 1 3Explanation:Take first element: 1Skip second element: 2Take third element: 3Skip fourth element: 4Input: arr[] = [1, 2, 3, 4, 5]

#### Examples

##### Example 1

- **Output:**
```text
1 3 5Explanation:Take first element: 1Skip second element: 2Take third element: 3Skip fourth element: 4Take fifth element: 5
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-30 12:48:39
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    vector<int> getAlternates(vector<int> &arr) {
        // code here
        vector<int> altarr;
        int arrSize = arr.size();
        for(int i = 0; i < arrSize; i+=2){
            altarr.push_back(arr[i]);
        }
        return altarr;
    }
};
```

*Generated on: 30/12/2026, 12:49:14*