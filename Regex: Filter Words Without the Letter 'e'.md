# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="825" height="206" alt="image" src="https://github.com/user-attachments/assets/b7e31547-5f82-4b8d-a48d-44fc4c9fa94d" />

## Output
<img width="848" height="63" alt="image" src="https://github.com/user-attachments/assets/b6eceb57-ffa9-4a43-8fa5-d1cf42d0f657" />

## Result
Thus, the Python program to filter list elements that do not contain the letter 'e' using regular expressions was executed successfully.
