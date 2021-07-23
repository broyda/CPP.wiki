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
Unlike Vectors, Set preserves insertion order. Duplicates are not allowed in a set. 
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
    // Delete an element from the set
    s.erase(13);
}
```
**Output**
```
-100 -12 1 13 15 
```

2. Checks existence of element in the Set
```C++
// Complexity: log(n)
int lowestElementGreaterThan(set<int> s, 
                             int val, 
                             bool strictlyGreaterThan) {
    // Checks if the element exist. If iterator equals s.end(), element is not present
    auto it = strictlyGreaterThan ? s.upper_bound(val) : s.lower_bound(val);
    if (it == s.end()) {
        cout << "Element does not exist " << endl;
        return -999;
    }
    cout << *it << endl;
    return *it;
}
```



