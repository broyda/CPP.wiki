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
## Strings
Convert int to string
```c++
int i = 10;
to_string(i);
```

## Vectors
Pre-fill constructor
```C++
// Creates a vector of size 10 and prefills all 10 places with a value 3.
vector<int> v{10, 3} 
```

Why is resize(n) important?  
```C++
vector<int> g;
g.resize(n);
g[2].push_back(something);
```
Without resize(...), the vector looks like []  
With resize(...), the vector will have n slots [  [] [] [] [] [] []  ] and therefore, the push_back() at the 2nd index will work.  

Assign default value
```C++
v.assign(n, 1);
```
# Print elements in a vector
```C++
void print(vector<int> const &a) {
   cout << "The vector elements are : ";
   for (int i = 0; i < a.size(); i++) {
        cout << a.at(i) << ' ';
   }
   cout << endl;
}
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
# Maps

1. Insert and print the elements in a map
```C++
void mapDemo() {
    map<int, int> m;
    m[1] = 100;
    m[2] = 200;
    m[13331] = 600;

    map<char, int> ch;
    string s = "hello world";

    for (char c : s) {
        ch[c]++;
    }
    for (auto elem : ch) {
        cout << elem.first << " - " << elem.second << "\n";
    }
    cout << ch['h'] << endl;
    cout << ch['s'] << endl;
}
```


2. Printing data contained a deeply nested map
```C++
map<string, pair<string, string>> myMap;
    myMap["x"] = {"1", "2"};
    myMap["y"] = {"3", "4"};

    for (auto [k, v] : myMap) {
        cout << "m[" << k << "] = (" << v.first << ", " << v.second << ") " << endl;
    }
```
**Output**
```
m[x] = (1, 2)
m[y] = (3, 4)
```

3. Sort the values in descending order.

```C++
bool cmp(pair<int, int>& a,
         pair<int, int>& b)
{
    return a.second > b.second;
}
  
void sort(map<int, int>& M) {
    vector<pair<int, int> > A;
  
    for (auto& it : M) {
        A.push_back(it);
    }
  
    sort(A.begin(), A.end(), cmp);
    /*for (auto& it : A) {
  
        cout << it.first << ' '
             << it.second << endl;
    }*/
}
```

**Output**
```

```










# Wrappers around lower_bound and upper_bound functions:

```C++
int eqOrgt(vector<int> a, int val) {
	auto low = lower_bound(a.begin(), a.end(), val);

	if (low != a.end()) {
		return low - a.begin();	
	}
	return -1;	
}

int gt(vector<int> a, int val) {
	auto high = upper_bound(a.begin(), a.end(), val);

	if (high != a.end()) {
		return high - a.begin();	
	}
	return -1;	
}
```

# Print Deque

```C++

void showdq(deque<int> g)
{
    if (g.size() == 0) return;
    deque<int>::iterator it;
    for (it = g.begin(); it != g.end(); ++it)
        cerr << '\t' << *it;
    cerr << '\n';
}
```
# Last element of a set
```C++
*my_set.rbegin() 
```






--------------------------------------------  
```C++

```

**Output**
```
-100 -12 1 13 15 
```
