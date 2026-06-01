# Q11 - Find Average Marks of Students Using Array and Object Methods

## Problem Statement

Given an array of student objects containing marks in different subjects, find the average marks of each student and return a new array with the student name and average marks.

### Input

```javascript id="z2d7lh"
const students = [
  {
    student1: {
      subject1: 44,
      subject2: 56,
      subject3: 87,
      subject4: 97,
      subject5: 37
    }
  },
  {
    student2: {
      subject1: 44,
      subject2: 56,
      subject3: 87,
      subject4: 97,
      subject5: 37
    }
  },
  {
    student3: {
      subject1: 44,
      subject2: 56,
      subject3: 87,
      subject4: 97,
      subject5: 37
    }
  }
];
```

### Expected Output

```javascript id="1vjlwm"
[
  { student1: { average: 64.2 } },
  { student2: { average: 64.2 } },
  { student3: { average: 64.2 } }
]
```

> Note: The actual average of (44 + 56 + 87 + 97 + 37) ÷ 5 is **64.2**.

---

## Solution

```javascript id="w6cifh"
const students = [
  {
    student1: {
      subject1: 44,
      subject2: 56,
      subject3: 87,
      subject4: 97,
      subject5: 37
    }
  },
  {
    student2: {
      subject1: 44,
      subject2: 56,
      subject3: 87,
      subject4: 97,
      subject5: 37
    }
  },
  {
    student3: {
      subject1: 44,
      subject2: 56,
      subject3: 87,
      subject4: 97,
      subject5: 37
    }
  }
];

const result = students.map(student => {
  const studentName = Object.keys(student)[0];

  const marks = Object.values(student[studentName]);

  const total = marks.reduce((sum, mark) => sum + mark, 0);

  const average = total / marks.length;

  return {
    [studentName]: {
      average: average
    }
  };
});

console.log(result);
```

---

## Explanation

### Step 1: Get Student Name

```javascript id="8y3f4e"
const studentName = Object.keys(student)[0];
```

Example:

```javascript id="nfdhkv"
Object.keys(student)
```

Output:

```javascript id="p4z7mo"
["student1"]
```

---

### Step 2: Get All Subject Marks

```javascript id="spwl7o"
const marks = Object.values(student[studentName]);
```

Output:

```javascript id="d1c08e"
[44, 56, 87, 97, 37]
```

---

### Step 3: Calculate Total Marks

```javascript id="56ehh9"
const total = marks.reduce((sum, mark) => sum + mark, 0);
```

Calculation:

```javascript id="crqmk2"
44 + 56 + 87 + 97 + 37 = 321
```

---

### Step 4: Calculate Average

```javascript id="t3j7tw"
const average = total / marks.length;
```

Calculation:

```javascript id="9hb77h"
321 / 5 = 64.2
```

---

## Working Table

| Student  | Total Marks | Subjects | Average |
| -------- | ----------- | -------- | ------- |
| student1 | 321         | 5        | 64.2    |
| student2 | 321         | 5        | 64.2    |
| student3 | 321         | 5        | 64.2    |

---

## Output

```javascript id="5gh84l"
[
  { student1: { average: 64.2 } },
  { student2: { average: 64.2 } },
  { student3: { average: 64.2 } }
]
```

---

## Methods Used

### Array Methods

* `map()`
* `reduce()`

### Object Methods

* `Object.keys()`
* `Object.values()`

---

## Conclusion

This solution uses:

* `map()` to process each student.
* `Object.keys()` to get the student name.
* `Object.values()` to get subject marks.
* `reduce()` to calculate the total marks.
* Average is calculated using:

```javascript id="1b2lxy"
Average = Total Marks / Number of Subjects
```

This approach is clean, efficient, and demonstrates the use of both array and object methods in JavaScript.
