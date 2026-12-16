# DSA-program

## Two Sum

The solution is in [two_sum.py](two_sum.py). It finds the indices of two numbers whose sum equals the target.

```python
class Solution:
	def twoSum(self, nums, target):
		seen = {}

		for i, num in enumerate(nums):
			complement = target - num

			if complement in seen:
				return [seen[complement], i]

			seen[num] = i
```

### How it works

1. `seen` stores each number encountered so far and its index.
2. For each number, `complement` is the value needed to reach `target`.
3. If that complement is already in `seen`, the method returns the earlier index and the current index.
4. Otherwise, the current number and index are added to `seen` for later lookups.

The lookup happens before storing the current number, so the same array element cannot be used twice. If no pair is found, this implementation returns `None`.

### Example

Input:

```python
nums = [2, 7, 11, 15]
target = 9
```

Output:

```text
[0, 1]
```

The values at indices `0` and `1` are `2` and `7`, and `2 + 7 = 9`.

Run the example with:

```sh
python two_sum.py
```

Time complexity: `O(n)` on average, because each number is processed once and dictionary lookups are average `O(1)`. Space complexity: `O(n)` in the worst case for the dictionary.