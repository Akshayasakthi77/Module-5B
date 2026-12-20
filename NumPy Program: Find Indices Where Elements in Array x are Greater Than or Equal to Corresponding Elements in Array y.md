# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program

import numpy as np

x = np.array([10, 4, 7, 15, 2])

y = np.array([6, 4, 9, 12, 8])

greater_than = x > y

equal_to = x == y

indices = np.where(greater_than | equal_to)

print("Array x:", x)

print("Array y:", y)

print("x > y :", greater_than)

print("x == y:", equal_to)

print("Indices where x >= y:", indices[0])


## Output
<img width="440" height="105" alt="image" src="https://github.com/user-attachments/assets/b40e42f3-3168-4af5-ad96-ff84b2712ccb" />

## Result
 Thus, the Python program using NumPy to find the indices where elements in array x are greater than or equal to the corresponding elements in array y using boolean indexing and np.where() was written, executed, and the output was verified successfully.
