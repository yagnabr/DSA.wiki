
```markdown
### Time and Space Complexity Analysis

```python
lst = [1, 3, 1, 3, 5, 1, 4, 7, 7]

def find_duplicates(lst):
    result = []
    seen = {}
    
    for val in lst:
        if val not in seen:
            seen[val] = 1
        else:
            result.append(val)
            
    return result

find_duplicates(lst)  # Output: [1, 3, 7]
```

### Time Complexity:

- **Iteration over List (`lst`)**: The function iterates through the list `lst` exactly once, performing constant-time operations for each element.
  - **Time Complexity**: \( O(n) \), where \( n \) is the number of elements in `lst`. This is because the time taken increases linearly with the size of the input list.

- **Checking and Updating Dictionary (`seen`)**: 
  - Checking if `val` is in `seen` (`val not in seen`) takes average \( O(1) \) time due to the average-case constant-time complexity of dictionary lookups in Python.
  - Adding `val` to `seen` (`seen[val] = 1`) also takes average \( O(1) \) time.
  - Therefore, operations involving `seen` within the loop contribute \( O(1) \) time complexity per iteration.

- **Appending to `result`**: When a duplicate is found (`else` clause), appending to the `result` list takes \( O(1) \) amortized time.

### Space Complexity:

- **Additional Space (`result` list)**: The `result` list stores elements that are duplicates, which can grow up to \( O(k) \) space, where \( k \) is the number of duplicates in `lst`.
  
- **Dictionary (`seen`)**: The dictionary `seen` stores unique elements encountered in `lst`.
  - **Space Usage**: In the worst case, `seen` could store all unique elements of `lst`, leading to \( O(n) \) space complexity, where \( n \) is the number of elements in `lst`.

- **Overall Space Complexity**: The dominant space complexity factor is \( O(n) \) due to the space used by `seen` in the worst case.

### Conclusion:

- **Time Complexity**: \( O(n) \)
- **Space Complexity**: \( O(n) \)

This analysis shows that the `find_duplicates` function efficiently finds and collects duplicate elements from the input list `lst` using a dictionary to track seen elements, with linear time complexity relative to the size of the input list and linear space complexity relative to the number of unique elements in the list.