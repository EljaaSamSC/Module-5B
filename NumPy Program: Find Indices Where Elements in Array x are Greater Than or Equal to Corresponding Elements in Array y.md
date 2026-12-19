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
~~~
import numpy as np

x = np.array([3, 5, 1, 8, 4])
y = np.array([2, 5, 4, 6, 7])

print("Array x:", x)
print("Array y:", y)
print("x > y :", x > y)
print("x == y:", x == y)
print("Indices where x >= y:", np.where(x >= y))
~~~
## Output

<img width="428" height="153" alt="image" src="https://github.com/user-attachments/assets/7330d0f3-4913-444a-8406-f11df8869e1e" />

## Result
Thus the program has been excecuted successfully.
