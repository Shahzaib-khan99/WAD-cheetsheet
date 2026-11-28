# JavaScript Array Methods 

## 1. Introduction to Array Methods

An array is a special variable in JavaScript that stores multiple values in one variable.

Example:

```javascript
let fruits = ["Apple", "Banana", "Mango", "Orange"];
console.log(fruits);
```

**Output:**
```text
["Apple", "Banana", "Mango", "Orange"]
```

JavaScript provides built-in array methods to perform operations such as:
- Accessing and processing array elements.
- Finding a particular value.
- Filtering values based on a condition.
- Creating a new array.
- Calculating a single result from many values.
- Arranging elements in order.

The six important array methods covered in these notes are:

1. `forEach()`
2. `find()`
3. `filter()`
4. `map()`
5. `reduce()`
6. `sort()`

---

## 2. forEach() Method

### Definition

The `forEach()` method executes a provided function once for every element in an array.

It is mainly used when we want to perform an action on every array element.

### Syntax

```javascript
array.forEach(function(element, index, array) {
    // Code to execute
});
```

### Parameters

| Parameter | Explanation |
|---|---|
| `element` | The current element being processed. |
| `index` | The position of the current element. |
| `array` | The original array being processed. |

### Example 1: Displaying array elements

```javascript
let numbers = [10, 20, 30, 40];

numbers.forEach(function(number) {
    console.log(number);
});
```

**Output:**
```text
10
20
30
40
```

### Example 2: Using the index

```javascript
let fruits = ["Apple", "Banana", "Mango"];

fruits.forEach(function(fruit, index) {
    console.log(index + ": " + fruit);
});
```

**Output:**
```text
0: Apple
1: Banana
2: Mango
```

### Example 3: Using an arrow function

```javascript
let numbers = [2, 4, 6, 8];

numbers.forEach(number => {
    console.log(number * 2);
});
```

**Output:**
```text
4
8
12
16
```

### Important points

- `forEach()` processes every element in the array.
- It does not create a new array.
- It returns `undefined`.
- It is useful for displaying values or performing actions.
- It does not stop early when a condition is met.
- It does not automatically change the original array, although the callback can modify it.

---

## 3. find() Method

### Definition

The `find()` method returns the **first element** in an array that satisfies a given condition.

If no element satisfies the condition, it returns `undefined`.

### Syntax

```javascript
array.find(function(element) {
    return condition;
});
```

### Example 1: Finding a number

```javascript
let numbers = [10, 15, 20, 25, 30];

let result = numbers.find(function(number) {
    return number > 20;
});

console.log(result);
```

**Output:**
```text
25
```

**Explanation:**

- 10 is not greater than 20.
- 15 is not greater than 20.
- 20 is not greater than 20.
- 25 satisfies the condition.
- The method returns 25 and stops searching.

### Example 2: Finding a student

```javascript
let students = [
    { name: "Ali", marks: 65 },
    { name: "Sara", marks: 85 },
    { name: "Ahmed", marks: 90 }
];

let student = students.find(function(item) {
    return item.marks > 80;
});

console.log(student);
```

**Output:**
```javascript
{ name: "Sara", marks: 85 }
```

### Example 3: When no value is found

```javascript
let numbers = [2, 4, 6, 8];

let result = numbers.find(number => number > 10);

console.log(result);
```

**Output:**
```text
undefined
```

### Important points

- `find()` returns only the first matching element.
- It stops searching after finding a match.
- It returns `undefined` if no match is found.
- It does not return an array.
- It does not modify the original array.

---

## 4. filter() Method

### Definition

The `filter()` method creates and returns a new array containing all elements that satisfy a given condition.

Unlike `find()`, it returns every matching element instead of only the first one.

### Syntax

```javascript
array.filter(function(element) {
    return condition;
});
```

### Example 1: Filtering even numbers

```javascript
let numbers = [1, 2, 3, 4, 5, 6];

let result = numbers.filter(function(number) {
    return number % 2 === 0;
});

console.log(result);
```

**Output:**
```text
[2, 4, 6]
```

**Explanation:**

The condition `number % 2 === 0` checks whether a number is even.

All numbers satisfying the condition are included in the new array.

### Example 2: Filtering students by marks

```javascript
let students = [
    { name: "Ali", marks: 45 },
    { name: "Sara", marks: 85 },
    { name: "Ahmed", marks: 70 },
    { name: "Ayesha", marks: 90 }
];

let passedStudents = students.filter(student => {
    return student.marks >= 50;
});

console.log(passedStudents);
```

**Output:**
```javascript
[
    { name: "Sara", marks: 85 },
    { name: "Ahmed", marks: 70 },
    { name: "Ayesha", marks: 90 }
]
```

### Example 3: Filtering words

```javascript
let names = ["Ali", "Ahmed", "Sara", "Ayesha"];

let result = names.filter(name => name.length > 3);

console.log(result);
```

**Output:**
```text
["Ahmed", "Sara", "Ayesha"]
```

### Important points

- `filter()` returns a new array.
- It includes all elements that satisfy the condition.
- It returns an empty array `[]` if no element matches.
- It does not modify the original array.
- It is useful for searching and selecting multiple values.

---

## 5. map() Method

### Definition

The `map()` method creates a new array by applying a function to every element of the original array.

It is mainly used to transform or change values.

### Syntax

```javascript
array.map(function(element) {
    return newValue;
});
```

### Example 1: Doubling numbers

```javascript
let numbers = [1, 2, 3, 4];

let result = numbers.map(function(number) {
    return number * 2;
});

console.log(result);
```

**Output:**
```text
[2, 4, 6, 8]
```

**Explanation:**

Each element is multiplied by 2, and the returned values are placed in a new array.

### Example 2: Converting names to uppercase

```javascript
let names = ["ali", "sara", "ahmed"];

let result = names.map(name => {
    return name.toUpperCase();
});

console.log(result);
```

**Output:**
```text
["ALI", "SARA", "AHMED"]
```

### Example 3: Extracting student names

```javascript
let students = [
    { name: "Ali", marks: 80 },
    { name: "Sara", marks: 90 },
    { name: "Ahmed", marks: 75 }
];

let names = students.map(student => student.name);

console.log(names);
```

**Output:**
```text
["Ali", "Sara", "Ahmed"]
```

### Important points

- `map()` returns a new array.
- It processes every element.
- The new array has the same number of elements as the original array.
- It is useful for transforming data.
- It does not modify the original array when used normally.

---

## 6. reduce() Method

### Definition

The `reduce()` method executes a function on every array element and combines the results into one final value.

It is commonly used to calculate a sum, product, total, or other accumulated result.

### Syntax

```javascript
array.reduce(function(accumulator, currentValue) {
    return updatedAccumulator;
}, initialValue);
```

### Parameters

| Parameter | Explanation |
|---|---|
| `accumulator` | Stores the result accumulated so far. |
| `currentValue` | The current element being processed. |
| `initialValue` | The starting value of the accumulator. |

### Example 1: Finding the sum

```javascript
let numbers = [10, 20, 30, 40];

let total = numbers.reduce(function(sum, number) {
    return sum + number;
}, 0);

console.log(total);
```

**Output:**
```text
100
```

### Step-by-step explanation

| Step | Accumulator (`sum`) | Current value | New result |
|---|---:|---:|---:|
| Initial | 0 | — | 0 |
| 1 | 0 | 10 | 10 |
| 2 | 10 | 20 | 30 |
| 3 | 30 | 30 | 60 |
| 4 | 60 | 40 | 100 |

The final answer is `100`.

### Example 2: Finding the product

```javascript
let numbers = [2, 3, 4];

let product = numbers.reduce((result, number) => {
    return result * number;
}, 1);

console.log(product);
```

**Output:**
```text
24
```

### Example 3: Finding the total price

```javascript
let prices = [100, 200, 300, 400];

let totalPrice = prices.reduce((total, price) => {
    return total + price;
}, 0);

console.log(totalPrice);
```

**Output:**
```text
1000
```

### Important points

- `reduce()` returns one accumulated result.
- It is useful for totals and calculations.
- The accumulator stores the previous result.
- The initial value is optional, but it is usually safer to provide one.
- An empty array without an initial value causes a `TypeError`.
- It does not normally modify the original array.

---

## 7. sort() Method

### Definition

The `sort()` method arranges the elements of an array in a particular order.

By default, JavaScript sorts elements as strings in ascending lexicographical order.

**Important:** `sort()` changes the original array.

### Syntax

```javascript
array.sort(compareFunction);
```

The comparison function is optional.

### Example 1: Sorting strings

```javascript
let fruits = ["Mango", "Apple", "Banana", "Orange"];

fruits.sort();

console.log(fruits);
```

**Output:**
```text
["Apple", "Banana", "Mango", "Orange"]
```

### Example 2: Sorting numbers in ascending order

```javascript
let numbers = [40, 10, 30, 20];

numbers.sort(function(a, b) {
    return a - b;
});

console.log(numbers);
```

**Output:**
```text
[10, 20, 30, 40]
```

### Example 3: Sorting numbers in descending order

```javascript
let numbers = [40, 10, 30, 20];

numbers.sort(function(a, b) {
    return b - a;
});

console.log(numbers);
```

**Output:**
```text
[40, 30, 20, 10]
```

### Understanding the comparison function

| Expression | Meaning |
|---|---|
| `a - b` | Sorts numbers in ascending order. |
| `b - a` | Sorts numbers in descending order. |
| Negative result | Places `a` before `b`. |
| Positive result | Places `b` before `a`. |
| Zero | Treats the two values as equal for ordering. |

### Example 4: Sorting objects by marks

```javascript
let students = [
    { name: "Ali", marks: 75 },
    { name: "Sara", marks: 95 },
    { name: "Ahmed", marks: 85 }
];

students.sort((a, b) => a.marks - b.marks);

console.log(students);
```

**Output:**
```javascript
[
    { name: "Ali", marks: 75 },
    { name: "Ahmed", marks: 85 },
    { name: "Sara", marks: 95 }
]
```

### Important points

- `sort()` arranges array elements.
- It modifies the original array.
- Its default sorting is string-based.
- Use a comparison function for numeric sorting.
- `a - b` sorts numbers in ascending order.
- `b - a` sorts numbers in descending order.
- It returns the sorted array.

---

# 8. Complete Comparison Table of All Array Methods

| Feature | forEach() | find() | filter() | map() | reduce() | sort() |
|---|---|---|---|---|---|---|
| Main purpose | Perform an action on each element | Find first matching element | Find all matching elements | Transform elements | Combine values | Arrange elements |
| Processes elements | Every element | Until first match or end | Every element | Every element | Every element | Compares elements |
| Returns | `undefined` | One element or `undefined` | New array | New array | One accumulated result | Sorted array |
| Creates a new array | No | No | Yes | Yes | No | No |
| Changes original array | Not automatically | No | No | No | Not normally | Yes |
| Uses a condition | Can | Yes | Yes | Can | Can | Uses comparator |
| Stops early | No | Yes, after first match | No | No | No | Not applicable |
| Common use | Displaying values | Finding one record | Selecting records | Changing values | Calculating totals | Sorting values |

---

# 9. Difference Between Similar Array Methods

## find() vs filter()

| find() | filter() |
|---|---|
| Returns the first matching element. | Returns all matching elements. |
| Returns a single value or `undefined`. | Returns an array. |
| Stops when it finds a match. | Checks all elements. |

Example:

```javascript
let numbers = [10, 20, 30, 40];

let first = numbers.find(n => n > 20);
let all = numbers.filter(n => n > 20);

console.log(first);
console.log(all);
```

**Output:**
```text
30
[30, 40]
```

## map() vs forEach()

| map() | forEach() |
|---|---|
| Creates and returns a new array. | Returns `undefined`. |
| Used to transform data. | Used to perform actions. |
| Can store transformed values in a new array. | Does not collect callback results. |

Example:

```javascript
let numbers = [1, 2, 3];

let mapped = numbers.map(n => n * 2);

let forEachResult = numbers.forEach(n => n * 2);

console.log(mapped);
console.log(forEachResult);
```

**Output:**
```text
[2, 4, 6]
undefined
```

## map() vs filter()

| map() | filter() |
|---|---|
| Transforms every element. | Selects elements based on a condition. |
| Usually keeps the same number of elements. | Can return fewer elements. |
| Returns transformed values. | Returns original matching elements. |

Example:

```javascript
let numbers = [1, 2, 3, 4];

let doubled = numbers.map(n => n * 2);
let even = numbers.filter(n => n % 2 === 0);

console.log(doubled);
console.log(even);
```

**Output:**
```text
[2, 4, 6, 8]
[2, 4]
```

## reduce() vs other methods

| Method | Result |
|---|---|
| `map()` | A new array of transformed values |
| `filter()` | A new array of selected values |
| `find()` | One matching element |
| `reduce()` | One accumulated result |

---

# 10. Callback Functions in Array Methods

A callback function is a function passed as an argument to another function.

Many array methods use callback functions to decide what action to perform on each element.

Example:

```javascript
let numbers = [1, 2, 3];

numbers.forEach(function(number) {
    console.log(number);
});
```

The function passed inside `forEach()` is the callback function.

The same callback idea is used in:

- `forEach()`
- `find()`
- `filter()`
- `map()`
- `reduce()`
- `sort()`

### Arrow function example

```javascript
let numbers = [1, 2, 3];

numbers.forEach(number => console.log(number));
```

Arrow functions provide a shorter way to write functions.

---

# 11. Important Extra Details

## A. Original array vs new array

| Method | Effect on original array |
|---|---|
| `forEach()` | Does not automatically change it |
| `find()` | Does not change it |
| `filter()` | Does not change it |
| `map()` | Does not change it |
| `reduce()` | Does not normally change it |
| `sort()` | Changes it |

## B. What happens when no element matches?

| Method | Result |
|---|---|
| `find()` | `undefined` |
| `filter()` | `[]` |
| `some()` | `false` |
| `every()` | `true` for an empty array |

The last two methods are additional array methods, included here for comparison.

## C. Common mistakes

1. Using `map()` when you do not need a new array.
2. Expecting `forEach()` to return an array.
3. Thinking `find()` returns every matching element.
4. Forgetting to use `return` in a callback that needs to produce a result.
5. Using `sort()` without a comparison function for numeric values.
6. Forgetting that `sort()` modifies the original array.
7. Calling `reduce()` on an empty array without an initial value.

## D. Safe numeric sorting without changing the original array

If you want to keep the original array unchanged, make a copy before sorting:

```javascript
let numbers = [40, 10, 30, 20];

let sortedNumbers = [...numbers].sort((a, b) => a - b);

console.log(sortedNumbers);
console.log(numbers);
```

**Output:**
```text
[10, 20, 30, 40]
[40, 10, 30, 20]
```

The spread operator `...` creates a shallow copy of the array.

---

# 12. Final Summary

| Method | Remember it as | Example purpose |
|---|---|---|
| `forEach()` | Do something for each element | Print every number |
| `find()` | Find the first match | Find the first student with marks above 80 |
| `filter()` | Select all matches | Get all passing students |
| `map()` | Change every element | Double every number |
| `reduce()` | Combine into one result | Calculate the total |
| `sort()` | Arrange elements | Sort numbers from smallest to largest |

### Easy way to remember

- **forEach = Do**
- **find = First**
- **filter = Select**
- **map = Transform**
- **reduce = Combine**
- **sort = Arrange**

### Conclusion

JavaScript array methods make it easier to work with collections of data. Each method has a different purpose. `forEach()` performs an action on each element, `find()` searches for the first matching element, `filter()` selects all matching elements, `map()` transforms elements, `reduce()` combines values into one result, and `sort()` arranges elements in order.

Understanding their differences, return values, callback functions, and effects on the original array helps you write clearer and more effective JavaScript programs.
