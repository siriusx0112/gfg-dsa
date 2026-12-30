## 01. Strongest Neighbour

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/strongest-neighbour/1?source=explore)

### Problem Description

**Task:** You are given an array arr[] consisting of positive integers. Return the maximum of all adjacent pairs in the array.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 2, 2, 3, 4, 5]
```
- **Output:**
```text
[2, 2, 3, 4, 5]
```
- **Explanation:** Maximum of arr[0] and arr[1] is 2, that of arr[1] and arr[2] is 2, ... and so on.

##### Example 2

- **Input:**
```text
arr[] = [5, 5]
```
- **Output:**
```text
[5]
```
- **Explanation:** We only have two elements so max of 5 and 5 is 5 only.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-30 22:53:33
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    vector<int> maxAdj(vector<int> &arr) {
        // code here
        int max;
        vector<int> maxArr;
        int arrSize = arr.size();
        for(int i = 0; i < arrSize - 1; i++){
            if(arr[i] > arr[i+1]){
                max = arr[i];
            }
            else{
                max = arr[i+1];
            }
            maxArr.push_back(max);
        }
        return maxArr;
    }
};
```

*Generated on: 30/12/2026, 22:54:35*