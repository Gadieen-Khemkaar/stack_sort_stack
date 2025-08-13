##  Sorted Stack Implementation

### **Overview**

This file contains two different methods to sort a stack so that the **largest element is on top**:

1. **Vector-based approach** (simple, uses extra space).
2. **Recursion-based approach** (space-efficient, no extra data structures used).

The `SortedStack` class:

```cpp
class SortedStack {
public:
    stack<int> s;
    void sort(); // sorts the stack in ascending order (largest on top)
};
```

---

## **1. Vector-Based Approach**

### **Algorithm**

1. Transfer all stack elements into a vector.
2. Sort the vector in ascending order using `std::sort`.
3. Push elements back into the stack in reverse order.

### **Code**

```cpp
#include <algorithm>
#include <vector>

void SortedStack::sort() {
    std::vector<int> vec;

    // Step 1: Move stack to vector
    while (!s.empty()) {
        vec.push_back(s.top());
        s.pop();
    }

    // Step 2: Sort ascending
    std::sort(vec.begin(), vec.end());

    // Step 3: Push back in reverse order
    for (int i = vec.size() - 1; i >= 0; i--) {
        s.push(vec[i]);
    }
}
```

### **Complexity**

* Time: **O(n log n)**
* Space: **O(n)** (vector storage)

---

## **2. Recursion-Based Approach (No Extra Vector)**

This method sorts the stack **in-place** using recursion.
The idea:

* Remove the top element.
* Recursively sort the remaining stack.
* Insert the removed element back into its correct position.

### **Helper Functions**

```cpp
void insertSorted(stack<int> &st, int element) {
    if (st.empty() || st.top() <= element) {
        st.push(element);
        return;
    }
    int topVal = st.top();
    st.pop();
    insertSorted(st, element);
    st.push(topVal);
}
```

### **Main Recursive Sort Function**

```cpp
void recursiveSort(stack<int> &st) {
    if (st.empty()) return;

    int topVal = st.top();
    st.pop();

    // Sort the remaining stack
    recursiveSort(st);

    // Insert topVal back in sorted position
    insertSorted(st, topVal);
}
```

### **Integrating with `SortedStack`**

```cpp
void SortedStack::sort() {
    recursiveSort(s);
}
```

---

## **Example**

**Input Stack (top → bottom):**

```
[3, 1, 4, 2]
```

**Output Stack (top → bottom):**

```
[4, 3, 2, 1]
```

---

## **Comparison**

| Method       | Time Complexity | Space Complexity            | Notes                             |
| ------------ | --------------- | --------------------------- | --------------------------------- |
| Vector-based | O(n log n)      | O(n)                        | Simple, easy to implement         |
| Recursive    | O(n²)           | O(n) (recursion call stack) | In-place, avoids extra containers |

---

## **Notes**

* The recursion-based method is more space-efficient in terms of auxiliary data structures but can be slower for large stacks due to **O(n²)** time complexity.
* For competitive programming, the vector-based approach is faster to code, while recursion is elegant for interview problems.
