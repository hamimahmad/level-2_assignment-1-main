# TypeScript Assignment - Level 2, Assignment 1

This repository contains solutions for the TypeScript Level 2 Assignment problems along with two technical blog posts written in Markdown format.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Solved Problems](#solved-problems)
- [Blog Posts](#blog-posts)
- [How to Run](#how-to-run)

---

## Project Overview

This project demonstrates beginner to intermediate TypeScript concepts including:

- Functions
- Type Guards
- Union Types
- Generics
- Interfaces
- Classes & Inheritance
- Array Manipulation

All assignment problems were solved using TypeScript with proper typing and clean code structure.

---

## Solved Problems

The `solutions.ts` file contains solutions for the following problems:

### Problem 1: filterEvenNumbers

Create a function that accepts an array of numbers and returns only the even numbers.

```typescript
filterEvenNumbers([1, 2, 3, 4, 5, 6]);

// Output:
[2, 4, 6]
```

---

### Problem 2: reverseString

Write a function that reverses a string.

```typescript
reverseString("typescript");

// Output:
"tpircsepyt"
```

---

### Problem 3: checkType

Use a union type and type guards to identify whether the input is a string or number.

```typescript
checkType("Hello");

// Output:
"String"

checkType(42);

// Output:
"Number"
```

---

### Problem 4: getProperty

Create a generic function that safely retrieves a property value from an object.

```typescript
const user = {
  id: 1,
  name: "John Doe",
  age: 21
};

getProperty(user, "name");

// Output:
"John Doe"
```

---

### Problem 5: toggleReadStatus

Create an interface `Book` and return a new object with an `isRead` property.

```typescript
const myBook = {
  title: "TypeScript Guide",
  author: "Jane Doe",
  publishedYear: 2024
};

toggleReadStatus(myBook);

// Output:
{
  title: "TypeScript Guide",
  author: "Jane Doe",
  publishedYear: 2024,
  isRead: true
}
```

---

### Problem 6: Person & Student Classes

Demonstrates inheritance using classes.

```typescript
const student = new Student("Alice", 20, "A");

student.getDetails();

// Output:
"Name: Alice, Age: 20, Grade: A"
```

---

### Problem 7: getIntersection

Returns the common elements from two arrays.

```typescript
getIntersection([1, 2, 3, 4, 5], [3, 4, 5, 6, 7]);

// Output:
[3, 4, 5]
```

---

## Blog Posts

This repository also contains two technical blog posts:

### 1. blog-1.md

**Title:**  
*Why "any" in TypeScript Can Become a Problem*

Topics Covered:

- Problems with `any`
- Runtime errors
- Safer alternative using `unknown`
- Type narrowing

---

### 2. blog-2.md

**Title:**  
*Understanding TypeScript Generics: Write Once, Use Everywhere*

Topics Covered:

- Introduction to Generics
- Generic functions
- Reusable code
- Type safety in TypeScript

---

## How to Run

### Install TypeScript

```bash
npm install -g typescript
```

---

### Compile the TypeScript File

```bash
tsc solutions.ts
```

---

### Run the JavaScript File

```bash
node solutions.js
```

---

### Alternative Using ts-node

```bash
npx ts-node solutions.ts
```