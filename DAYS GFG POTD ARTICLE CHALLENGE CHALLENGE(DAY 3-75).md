## 01. 75 DAYS GFG POTD ARTICLE CHALLENGE CHALLENGE(DAY 3/75)

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-a-string/1)

### Problem Description

**Task:** Given a string s, reverse the string.Examples:Input: s = "Geeks"

#### Examples

##### Example 1

- **Output:**
```text
"skeeG"
```

##### Example 2

- **Input:**
```text
s = "for"
```
- **Output:**
```text
"a"
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-11 00:23:33
- **Status:** Correct
- **Marks:** 0

```java
import java.util.Stack;
class Solution {
  public static String reverseString(String s) {
    Stack<Character> st = new Stack<>();
    StringBuilder res = new StringBuilder();
    for (int i = 0; i < s.length(); i++) {
      st.push(s.charAt(i));
    }
    while (!st.isEmpty()) {
      char c = st.peek();
      st.pop();
      res.append(c);
    }
    return res.toString();
  }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-11 00:21:05
- **Status:** Correct
- **Marks:** 1

```java
import java.util.Stack;
class Solution {
  public static String reverseString(String s) {
    Stack<Character> st = new Stack<>();
    StringBuilder res = new StringBuilder();
    for (int i = 0; i < s.length(); i++) {
      st.push(s.charAt(i));
    }
    while (!st.isEmpty()) {
      char c = st.peek();
      st.pop();
      res.append(c);
    }
    return res.toString();
  }
}
```

*Generated on: 11/12/2026, 12:54:41 am*