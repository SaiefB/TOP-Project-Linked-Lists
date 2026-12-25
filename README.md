# Linked List

A JavaScript implementation of a **singly linked list**, developed as part of [The Odin Project](https://www.theodinproject.com/) JavaScript curriculum.

This project explores fundamental computer science concepts, including data structures, object-oriented programming, node references, and linked list traversal. The goal is to build a linked list from scratch without relying on JavaScript's built-in arrays to manage the underlying structure.

## Overview

A linked list is a linear data structure consisting of individual elements called **nodes**. Each node stores a value and a reference to the next node in the sequence.

Unlike arrays, linked lists do not require elements to be stored in contiguous memory locations. Instead, nodes are connected through references, allowing elements to be added and removed by updating these connections.

This project implements a **singly linked list**, where each node points to the next node in the list. The final node points to `null`, indicating the end of the list.

## Features

The implementation consists of two main classes:

### 1. Node

The `Node` class represents an individual element within the linked list.

Each node contains two properties:

| Property   | Description                                               |
| ---------- | --------------------------------------------------------- |
| `value`    | Stores the data held by the node.                         |
| `nextNode` | References the next node in the list. Defaults to `null`. |

### 2. LinkedList

The `LinkedList` class represents and manages the entire linked list.

It provides methods for inserting, removing, accessing, searching, and traversing nodes.

## Methods

The following methods are implemented within the `LinkedList` class.

### Adding nodes

| Method           | Description                                                  |
| ---------------- | ------------------------------------------------------------ |
| `append(value)`  | Creates a new node and adds it to the end of the list.       |
| `prepend(value)` | Creates a new node and adds it to the beginning of the list. |

### Accessing nodes

| Method      | Description                                                                                           |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| `size()`    | Returns the total number of nodes in the list.                                                        |
| `head()`    | Returns the value of the first node. Returns `undefined` if the list is empty.                        |
| `tail()`    | Returns the value of the final node. Returns `undefined` if the list is empty.                        |
| `at(index)` | Returns the value at the specified zero-based index. Returns `undefined` if the index does not exist. |

### Removing nodes

| Method    | Description                                                                             |
| --------- | --------------------------------------------------------------------------------------- |
| `shift()` | Removes the first node and returns its value. Returns `undefined` if the list is empty. |
| `pop()`   | Removes the final node and returns its value. Returns `undefined` if the list is empty. |

### Searching the list

| Method             | Description                                                                                                    |
| ------------------ | -------------------------------------------------------------------------------------------------------------- |
| `contains(value)`  | Checks whether a specified value exists in the list. Returns `true` or `false`.                                |
| `findIndex(value)` | Returns the index of the first node containing the specified value. Returns `-1` if the value cannot be found. |

### String representation

| Method       | Description                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------- |
| `toString()` | Converts the linked list into a readable string representation. Returns an empty string if the list is empty. |

Example output:

```text
( 10 ) -> ( 20 ) -> ( 30 ) -> null
```

## Usage

Create a new linked list instance:

```javascript
const list = new LinkedList();
```

Add values to the list:

```javascript
list.append(10);
list.append(20);
list.append(30);

list.prepend(5);
```

The resulting linked list:

```text
( 5 ) -> ( 10 ) -> ( 20 ) -> ( 30 ) -> null
```

Access elements:

```javascript
list.size(); // 4
list.head(); // 5
list.tail(); // 30
list.at(2); // 20
```

Search for values:

```javascript
list.contains(20); // true
list.contains(50); // false

list.findIndex(20); // 2
list.findIndex(50); // -1
```

Remove elements:

```javascript
list.shift(); // Removes and returns 5
list.pop(); // Removes and returns 30
```

Display the list:

```javascript
console.log(list.toString());
```

Output:

```text
( 10 ) -> ( 20 ) -> null
```

_Note: These examples assume the `Node` and `LinkedList` classes have been imported or are available in the current JavaScript environment._

## Technologies Used

- **JavaScript (ES6+)** – Implementation of the linked list and its associated methods.
- **Node.js** – JavaScript runtime for executing and testing the implementation.
- **Git & GitHub** – Version control and project management.

## Key Learning Objectives

Through this project, I aim to develop a deeper understanding of:

- **Data structures:** Understanding how linked lists store and organise data.
- **Object-oriented programming:** Using classes to structure and manage related functionality.
- **Node references:** Understanding how nodes connect through references to other objects.
- **Traversal:** Iterating through a linked list to locate, access, and manipulate nodes.
- **Algorithmic thinking:** Developing logical solutions to common data structure operations.
- **Edge cases:** Handling empty lists, invalid indexes, and lists containing a single node.
- **Problem-solving:** Breaking down complex operations into smaller, manageable steps.

## Project Context

This project is part of [The Odin Project](https://www.theodinproject.com/), an open-source curriculum designed to teach web development through practical, hands-on projects.

The Linked List assignment is part of the JavaScript section, focusing on developing an understanding of computer science fundamentals and implementing common data structures from scratch.

**Assignment:** [Linked Lists – The Odin Project](https://www.theodinproject.com/lessons/javascript-linked-lists)

## Author

Developed as part of my journey towards becoming a software engineer, with a focus on strengthening my JavaScript skills and understanding of computer science fundamentals.
