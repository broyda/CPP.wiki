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
```
s.at(i) = 'X' 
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