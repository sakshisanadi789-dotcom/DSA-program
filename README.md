# DSA-program

## Two Sum

The solution is in [two_sum.py](two_sum.py). It finds the indices of two numbers whose sum equals the target.

```python
class Solution:
	def twoSum(self, nums, target):
		seen = {}
		for i, num in enumerate(nums):
			need = target - num
			if need in seen:
				return [seen[need], i]
			seen[num] = i
```

### How it works

1. `seen` stores each number encountered so far and its index.
2. For each number, `need` is the value needed to reach `target`.
3. If `need` is already in `seen`, the method returns the earlier index and the current index.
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

## Add Two Numbers

The linked-list solution is in [add_two_numbers.py](add_two_numbers.py). Each list stores a number in reverse digit order: the head contains the ones digit.

### How it works

1. `dummy` is a starter node that makes it easy to build the result list; `curr` tracks its last node.
2. The loop continues while either input has digits left or a carry remains.
3. Missing digits are treated as `0`. The two digits and `carry` are added into `total`.
4. `total % 10` gives the digit to append, and `total // 10` becomes the carry for the next position.
5. The input pointers advance, and the completed result starts at `dummy.next`.

The file defines `ListNode` and includes helper functions so the example can run on its own.

### Example

Input lists:

```text
[2, 4, 3] represents 342
[5, 6, 4] represents 465
```

Output:

```text
[7, 0, 8]
```

The result list is also in reverse digit order, so `[7, 0, 8]` represents `807` (`342 + 465`). Run the example with:

```sh
python add_two_numbers.py
```

Time complexity is `O(max(m, n))`, where `m` and `n` are the input list lengths. The result uses `O(max(m, n))` space.

## Palindrome Number

The solution is in [palindrome_number.py](palindrome_number.py). It checks whether an integer reads the same forward and backward by reversing its digits.

### How it works

1. `original` saves the input before `x` is changed.
2. Negative numbers return `False`, since the minus sign cannot be mirrored as a digit.
3. Each loop takes the last digit with `x % 10` and appends it to `reverse`.
4. `x // 10` removes the last digit. When all digits are processed, the method compares `original` with `reverse`.

For `x = 0`, the loop does not run, and the comparison correctly returns `True`.

### Example

Input:

```python
x = 121
```

Output:

```text
True
```

Run the example with:

```sh
python palindrome_number.py
```

Time complexity is `O(d)` and space complexity is `O(1)`, where `d` is the number of digits in `x`.

## Longest Substring Without Repeating Characters

The solution is in [longest_substring.py](longest_substring.py). It uses a sliding window and a set to find the length of the longest substring that contains no repeated characters.

### Code explanation

1. `char_set` stores the characters in the current window.
2. `left` is the left boundary of the window, and `max_length` stores the longest window found.
3. `right` moves through the string one character at a time.
4. If `s[right]` is already in `char_set`, the code removes characters from the left until `s[right]` is no longer in the window.
5. The character at `s[right]` is added to `char_set`, and the current window length is compared with `max_length`.
6. After the loop, `max_length` is returned.

For example, with `abcabcbb`, the longest substring is `abc`, so the answer is `3`.

### Example output

The file prints results for `abcabcbb`, `bbbbb`, and `pwwkew`:

```text
abcabcbb: 3
bbbbb: 1
pwwkew: 3
```

Run the example with:

```sh
python longest_substring.py
```

Time complexity is `O(n)` for a typical run because each character is added and removed from the window at most once. The set uses `O(k)` space, where `k` is the number of distinct characters in the window (bounded by the character set used).

## Longest Common Prefix

The solution is in [longest_common_prefix.py](longest_common_prefix.py). It finds the longest prefix shared by every string in the input list.

### Code explanation

1. `strs` is checked first. If the list is empty, `""` is returned.
2. `prefix` initially stores the first string.
3. Each remaining `word` is compared with `prefix` using `word.startswith(prefix)`.
4. If the word does not start with the current prefix, one character is removed from the end of `prefix` using `prefix[:-1]`.
5. This trimming continues until the word starts with `prefix` or `prefix` becomes empty.
6. If `prefix` becomes empty, there is no common prefix and `""` is returned.
7. After all words are checked, the remaining `prefix` is returned.

For example, `["flower", "flow", "flight"]` has `fl` as the common prefix.

### Example output

Running [longest_common_prefix.py](longest_common_prefix.py) prints:

```text
['flower', 'flow', 'flight']: fl
['dog', 'racecar', 'car']: 
['interspecies', 'interstellar', 'interstate']: inters
```

Run the example with:

```sh
python longest_common_prefix.py
```

In the worst case, characters may be removed from the first string for several words. Let `n` be the number of strings and `m` be the length of the first string. The worst-case time complexity can be `O(n * m)`, and the additional space complexity is `O(m)` for a sliced prefix in Python (the result/prefix storage).