## 01. Next Greater Element

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1)

### Problem Description

**Task:** You are given an array arr[] of integers, the task is to find the next greater for each element of the array in order of their appearance in the array. Next greater element of an element in the array is the nearest element on the right which is greater than the current element.If there does not exist next greater of current element, then next greater element for current element is -1.ExamplesInput: arr[] = [1, 3, 2, 4]

#### Examples

##### Example 1

- **Output:**
```text
[3, 4, 4, -1]
```
- **Explanation:** The next larger element to 1 is 3, 3 is 4, 2 is 4 and for 4, since it doesn't exist, it is -1.

##### Example 2

- **Input:**
```text
arr[] = [6, 8, 0, 1, 3]
```
- **Output:**
```text
[-1, -1, -1, -1]
```
- **Explanation:** There is no next greater element for any of the elements in the array, so all are -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (4)

#### Solution 1 (Java)

- **Submitted:** 2026-12-14 19:08:24
- **Status:** Correct
- **Marks:** 0

```java
import java.util.Stack;
import java.util.ArrayList;
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
        Stack<Integer> st=new Stack<>();
        ArrayList<Integer> List=new ArrayList<>();
        int n=arr.length;
        int[] res = new int[n];
        res[n-1]=-1;
        st.push(arr[n-1]);
        for(int i=n-2;i>=0;i--){
            while(!st.isEmpty() && st.peek()<=arr[i]){
                st.pop();
            }
            if(st.isEmpty()){
                res[i]=-1;
            }
            else{
                res[i]=st.peek();
            }
            st.push(arr[i]);
        }
            for (int i = 0; i < n; i++) {
                List.add(res[i]);
        }
       return List;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-14 19:06:01
- **Status:** Correct
- **Marks:** 0

```java
import java.util.Stack;
import java.util.ArrayList;
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
        Stack<Integer> st=new Stack<>();
        ArrayList<Integer> List=new ArrayList<>();
        int n=arr.length;
        int[] res = new int[n];
        res[n-1]=-1;
        st.push(arr[n-1]);
        for(int i=n-2;i>=0;i--){
            while(!st.isEmpty() && st.peek()<=arr[i]){
                st.pop();
            }
            if(st.isEmpty()){
                res[i]=-1;
            }
            else{
                res[i]=st.peek();
            }
            st.push(arr[i]);
        }
            for (int i = 0; i < n; i++) {
                List.add(res[i]);
        }
       return List;
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2026-12-13 22:21:22
- **Status:** Correct
- **Marks:** 0

```java
import java.util.Stack;
import java.util.ArrayList;
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
        Stack<Integer> st=new Stack<>();
        ArrayList<Integer> List=new ArrayList<>();
        int n=arr.length;
        int[] res = new int[n];
        res[n-1]=-1;
        st.push(arr[n-1]);
        for(int i=n-2;i>=0;i--){
            while(!st.isEmpty() && st.peek()<=arr[i]){
                st.pop();
            }
            if(st.isEmpty()){
                res[i]=-1;
            }
            else{
                res[i]=st.peek();
            }
            st.push(arr[i]);
        }
            for (int i = 0; i < n; i++) {
                List.add(res[i]);
        }
       return List;
    }
}
```

#### Solution 4 (Java)

- **Submitted:** 2026-12-13 22:21:12
- **Status:** Correct
- **Marks:** 4

```java
import java.util.Stack;
import java.util.ArrayList;
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
        Stack<Integer> st=new Stack<>();
        ArrayList<Integer> List=new ArrayList<>();
        int n=arr.length;
        int[] res = new int[n];
        res[n-1]=-1;
        st.push(arr[n-1]);
        for(int i=n-2;i>=0;i--){
            while(!st.isEmpty() && st.peek()<=arr[i]){
                st.pop();
            }
            if(st.isEmpty()){
                res[i]=-1;
            }
            else{
                res[i]=st.peek();
            }
            st.push(arr[i]);
        }
            for (int i = 0; i < n; i++) {
                List.add(res[i]);
        }
       return List;
    }
}
```

*Generated on: 14/12/2026, 7:09:04 pm*