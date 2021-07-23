## Algorithms  
```
There are a few differences with Java, for example, you have to do some pointer arithmetic to get the indices (!!!) etc.  

For sorted lists  
binary_search(arr, arr + n, key)
lower_bound() >= key
upper_bound() >key
subtract upper_bound() and lower_bound() to get frequency (# of occurances) of an element in a sorted list
max
min
next_permutation
customized compare passed inside STL functions

```

## Set
Unlike Vectors, Set preserves insertion order.  
```C++
void setDemo() {
    set<int> s;
    s.insert(1);
    s.insert(15);
    s.insert(13);
    s.insert(-12);
    s.insert(-100);

    for (auto num : s) {
        cout << num << " ";
    }
}
```
**Output**
```
-100 -12 1 13 15 
```

2. Checks existence of element in the Set
```C++
bool isElementPresent(set<int> s, int val) {
    auto it = s.find(val);
    // 2. Checks if the element exist. If iterator equals s.end(), element is not present
    if (it == s.end()) {
        cout << "Element " << val << " is not present" << endl;
        return false;
    } else {
        cout << "Element " << *it << " is present" << endl;
        return true;
    }
}
```



