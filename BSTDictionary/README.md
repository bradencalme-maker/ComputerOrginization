# Binary Search Tree Dictionary

This C++ coursework project stores integer keys and double values in a binary search tree. The dictionary operations wrap the tree and node implementation in `BST.cpp` and `BSTNode.cpp`.

## Build and run

From this directory, use a C++ compiler such as GCC.

```sh
g++ -std=c++17 main.cpp BSTDictionary.cpp BST.cpp BSTNode.cpp -o bst-dictionary
./bst-dictionary
```

The demo in `main.cpp` runs sample insertions, lookups, and removals and prints the results alongside expectations documented in the source.
