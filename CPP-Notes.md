# Struct versus class  
Struct cannot have functions  

Unlike java a static variable need to be initialized outside the class also (in addition to inside the class)!

```
const int a = 32;
```
Manipulators in C++  
iomanip setw(4) -> right justify  
# String

Change character at ith position  
```c++
s.at(i) = 'X' 
```

Loop through all character in a string
```c++
for (auto c: s) {
  cout << c << endl;
}
```

Malloc -> Allocates memory in heap  

# Pointers
char* s = "hello" -> creates string in heap  
null -> nullptr in C++  
str.rfind -> index of first occurance from the right


# Operator overloading
```C++
int operator[] (int i) {
   return arr[i]
}
```

# Constant function  
Cannot modify data members of the class inside it. If the function argument is const instead, then you cannot modify that specific argument.
```C++
int doSomething(int i) const{
   return arr[i]
}
```

# swap function
```C++
swap(a[i], a[j]) 
```
and not 
```C++
swap(n, m)
```

# sort an array in ascending order (default behavior)
```C++
sort(arr, arr + n);
```

# sort an array in descending order
```C++
sort(arr, arr + n, greater<int>());
```

# Minimum of ANY number in an array. Use the parenthesis ({})
```C++
min({a[i], a[i+1], a[i+2], a[i+3]})
```
and not
```C++
min(a[i], a[i+1], a[i+2], a[i+3])
```

# Read multiple bits of standard input
```C++
int sum, n;
cin >> sum >> n;

```

# T
```C++

```