## 01. Min and Max in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-minimum-and-maximum-element-in-an-array4428/1?source=explore)

### Problem Description

**Task:** Given an array arr[], find the minimum and maximum elements in the array.Examples:Input: arr[] = [1, 4, 3, 5, 8, 6]

#### Examples

##### Example 1

- **Output:**
```text
[10, 10]Explanation: Since there is single element, both min and max are same.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-30 10:19:25
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    vector<int> getMinMax(vector<int> &arr) {
        // code here
        int arrSize = arr.size();
        int min = arr[0];
        int max = arr[0];
        for(int i = 0; i < arrSize; i++){
            if(arr[i] < min){
                min = arr[i];
            }
            if(arr[i] > max){
                max = arr[i];
            }
        }
        return {min, max};
    }
};
```

*Generated on: 30/12/2026, 10:19:53*