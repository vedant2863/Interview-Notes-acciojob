
# JavaScript Coding Practice: Strings, Arrays & Objects

A collection of **50 JavaScript coding questions** organized by difficulty. These exercises focus on problem-solving with strings, arrays, numbers, and objects.

## Table of Contents

- [Very Basic — 15 Questions](#very-basic--15-questions)
- [Intermediate — 20 Questions](#intermediate--20-questions)
- [Advanced — 15 Questions](#advanced--15-questions)

---

## Very Basic — 15 Questions

### 1. Reverse a String
- Input: `"hello"`
- Output: `"olleh"`

### 2. Check if a String is a Palindrome
- Input: `"madam"`
- Output: `true`

### 3. Count Vowels and Consonants
- Input: `"javascript"`
- Output: `Vowels: 3, Consonants: 7`

### 4. Factorial of a Number
- Input: `5`
- Output: `120`

### 5. Fibonacci Sequence up to n Terms
- Input: `6`
- Output: `[0, 1, 1, 2, 3, 5]`

### 6. Check if a Number is Prime
- Input: `7`
- Output: `true`

### 7. Find Largest and Smallest Numbers in an Array
- Input: `[3, 9, 1, 44, 6]`
- Output: `Largest: 44, Smallest: 1`

### 8. Sum of Elements in an Array
- Input: `[1, 2, 3, 4]`
- Output: `10`

### 9. Average of Numbers in an Array
- Input: `[10, 20, 30]`
- Output: `20`

### 10. Swap Two Numbers Without Using a Third Variable
- Input: `a = 5, b = 10`
- Output: `a = 10, b = 5`

### 11. Find String Length Without Using `.length`
- Input: `"hello"`
- Output: `5`

### 12. Find Index of First Occurrence of a Character
- Input: `"javascript", "a"`
- Output: `1`

### 13. Capitalize First Letter of Each Word
- Input: `"i love javascript"`
- Output: `"I Love JavaScript"`

### 14. Check if a Number is Even or Odd (Without Using `%`)
- Input: `11`
- Output: `"Odd"`

### 15. Count Digits in a Number
- Input: `12345`
- Output: `5`

---

## Intermediate — 20 Questions

### 1. Remove Duplicates from an Array
- Input: `[1, 2, 2, 3, 4, 4, 5]`
- Output: `[1, 2, 3, 4, 5]`

### 2. Find Second Largest Number
- Input: `[10, 5, 20, 8]`
- Output: `10`

### 3. Most Frequent Element in an Array
- Input: `[1, 2, 2, 3, 3, 3, 4]`
- Output: `3`

### 4. Intersection of Two Arrays
- Input: `[1, 2, 3], [2, 3, 4]`
- Output: `[2, 3]`

### 5. Union of Two Arrays
- Input: `[1, 2, 3], [3, 4, 5]`
- Output: `[1, 2, 3, 4, 5]`

### 6. Difference Between Two Arrays
- Input: `[1, 2, 3], [2, 3, 4]`
- Output: `[1, 4]`
- Note: Return elements present in either array but not in both (symmetric difference).

### 7. Reverse Words in a String
- Input: `"Hello World"`
- Output: `"World Hello"`

### 8. Find Longest Word in a String
- Input: `"I love programming"`
- Output: `"programming"`

### 9. Count Occurrences of Each Character
- Input: `"apple"`
- Output: `{ a: 1, p: 2, l: 1, e: 1 }`

### 10. Check if Two Strings are Anagrams
- Input: `"listen", "silent"`
- Output: `true`

### 11. Sort Array Without Using `.sort()`
- Input: `[5, 3, 8, 1]`
- Output: `[1, 3, 5, 8]`

### 12. Flatten a Nested Array
- Input: `[1, [2, [3, 4]], 5]`
- Output: `[1, 2, 3, 4, 5]`

### 13. Remove Falsy Values from an Array
- Input: `[0, 1, false, 2, "", 3, null]`
- Output: `[1, 2, 3]`

### 14. Group Objects by Property

**Input:**
```javascript
[
  { name: "Alice", role: "dev" },
  { name: "Bob", role: "tester" },
  { name: "Eve", role: "dev" }
]
```

**Output:**
```javascript
{
  dev: [
    { name: "Alice", role: "dev" },
    { name: "Eve", role: "dev" }
  ],
  tester: [
    { name: "Bob", role: "tester" }
  ]
}
```

### 15. Convert String into Title Case
- Input: `"hello world"`
- Output: `"Hello World"`

### 16. Reverse Only Vowels in a String
- Input: `"hello"`
- Output: `"holle"`

### 17. Maximum Sum Subarray (Kadane's Algorithm)
- Input: `[-2, 1, -3, 4, -1, 2, 1, -5, 4]`
- Output: `6`
- Subarray: `[4, -1, 2, 1]`

### 18. Find All Pairs with Sum = k
- Input: `[1, 2, 3, 4, 5], k = 6`
- Output: `[[1, 5], [2, 4]]`

### 19. Remove Duplicate Characters from a String
- Input: `"programming"`
- Output: `"progamin"`

### 20. First Non-Repeating Character
- Input: `"swiss"`
- Output: `"w"`

---

## Advanced — 15 Questions

*These questions focus on strings, arrays, and objects.*

### 1. Rotate Array by k Steps
- Input: `[1, 2, 3, 4, 5], k = 2`
- Output: `[4, 5, 1, 2, 3]`

### 2. Array Chunking
- Input: `[1, 2, 3, 4, 5], size = 2`
- Output: `[[1, 2], [3, 4], [5]]`

### 3. Flatten Object
- Input: `{ a: 1, b: { c: 2, d: 3 } }`
- Output: `{ a: 1, "b.c": 2, "b.d": 3 }`

### 4. Deep Clone Object
- Input: `{ a: 1, b: { c: 2 } }`
- Output: A new object with the same values but no shared nested object references with the original.

### 5. Check if Two Objects are Shallowly Equal
- Input: `{ a: 1, b: 2 }, { a: 1, b: 2 }`
- Output: `true`

### 6. Sum of All Even Numbers in an Array
- Input: `[1, 2, 3, 4, 5, 6]`
- Output: `12`

### 7. Count Words in a String
- Input: `"I love coding in JS"`
- Output: `5`

### 8. Longest Substring Without Repeating Characters
- Input: `"abcabcbb"`
- Output: `"abc"` (Length: 3)

### 9. Check if String Has All Unique Characters
- Input: `"abcdefa"`
- Output: `false`

### 10. Most Occurring Word in a Sentence
- Input: `"this is a test this is only a test"`
- Output: `"this"` or `"is"` (both occur the maximum number of times).

### 11. Common Characters Between Two Strings
- Input: `"hello", "world"`
- Output: `["l", "o"]`
- Note: Return each common character only once.

### 12. Find Missing Number in Array (1 to n)
- Input: `[1, 2, 4, 5], n = 5`
- Output: `3`

### 13. Find Duplicate Elements in an Array
- Input: `[1, 2, 3, 2, 4, 5, 1]`
- Output: `[2, 1]`
- Note: Return each duplicated value once, in the order its second occurrence is encountered.

### 14. String Compression (Run-Length Encoding)
- Input: `"aaabbcddd"`
- Output: `"a3b2c1d3"`

### 15. Remove Duplicates In Place from a Sorted Array
- Input: `[1, 1, 2, 2, 3, 3, 4]`
- Output: `[1, 2, 3, 4]`
- New Length: `4`
- Note: Modify the original array in place and return the new logical length.

---

## Practice Guidelines

- Try solving each problem before looking up a solution.
- Start with a basic approach, then try to optimize it.
- Consider edge cases such as empty strings, empty arrays, negative numbers, and repeated values.
- Explain the time and space complexity of your solution.
- Use appropriate JavaScript methods unless a question explicitly restricts them.
- Write clean code with meaningful variable names.
- Test your solutions with multiple inputs.

## Suggested Function Naming Convention

Use `camelCase` for function names.

Examples:
- `reverseString()`
- `isPalindrome()`
- `countVowelsAndConsonants()`
- `findSecondLargest()`
- `flattenArray()`
- `findLongestSubstring()`

**Happy Coding!**
