# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
import pandas as pd

import numpy as np

exam_data = {

    'name': ['Anastasia', 'Dima', 'Katherine', 'James', 'Emily'],
    
    'score': [12.5, 9, 16.5, np.nan, 9],
    
    'attempts':,
    
    'qualify': ['yes', 'no', 'yes', 'no', 'no']
    
}

labels = ['a', 'b', 'c', 'd', 'e']

df = pd.DataFrame(exam_data, index=labels)

print(df)


## Output
<img width="918" height="515" alt="image" src="https://github.com/user-attachments/assets/ea58436e-fed3-42c4-abff-1b8da546e68d" />

## Result
Thus, the Python program using Pandas and NumPy to create and display a DataFrame from the exam_data dictionary with custom index labels was written, executed, and the output was verified successfully.
