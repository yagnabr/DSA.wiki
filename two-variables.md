Here's the analysis of time complexity and space complexity for the `maxProduct` function applied to the list `nums = [-100, -99, 3, 4]`, presented in Markdown format:

### `maxProduct` Function Analysis:

```python
nums = [-100, -99, 3, 4]

def maxProduct(nums: List[int]) -> int:
    max_val = float('-inf')
    max_val_1 = float('-inf')
    min_val = float('inf')
    min_val_1 = float('inf')
    
    for val in nums:
        if val > max_val:
            max_val_1 = max_val
            max_val = val
        elif val > max_val_1:
            max_val_1 = val
            
        if val < min_val:
            min_val_1 = min_val
            min_val = val
        elif val < min_val_1:
            min_val_1 = val
        
    max_res = (max_val - 1) * (max_val_1 - 1)
    min_res = (min_val - 1) * (min_val_1 - 1)

    return max(max_res, min_res)

print(maxProduct(nums))  # Output: 9900
```

### Time Complexity:

- **Initialization**: Setting initial values for `max_val`, `max_val_1`, `min_val`, and `min_val_1` are constant-time operations \( O(1) \).
  
- **Iteration over `nums`**: The function iterates through the list `nums` exactly once, so this operation takes \( O(n) \) time, where \( n \) is the number of elements in `nums`.

- **Finding Maximum and Minimum Values**: Within the loop, each comparison and assignment operation (`if` and `elif` statements) is constant-time \( O(1) \).

- **Calculating Results**: Computing `max_res` and `min_res` involves basic arithmetic operations, which are also constant-time \( O(1) \).

Therefore, the overall time complexity of `maxProduct` is \( O(n) \), where \( n \) is the number of elements in `nums`.

### Space Complexity:

- **Variables**: The function uses a constant number of extra variables (`max_val`, `max_val_1`, `min_val`, `min_val_1`, `max_res`, `min_res`), each taking up constant space \( O(1) \).

Therefore, the space complexity of `maxProduct` is \( O(1) \), indicating that it uses a constant amount of extra space regardless of the size of the input list `nums`.

### Conclusion:

- **Time Complexity**: \( O(n) \), where \( n \) is the number of elements in `nums`.
- **Space Complexity**: \( O(1) \).

This analysis shows that the `maxProduct` function efficiently computes the maximum product of two distinct elements in the list `nums` with optimal time and space complexities.