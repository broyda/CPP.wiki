# Pattern 1
If only single input and a significantly large numbers of queries on that one input, precompute all results.

# Pattern 2
If order of solutions does not matter, eg. duplicates are possible then partition into mutually exclusive:  
if (contains this element) versus   
if (this does **not** contain this element)