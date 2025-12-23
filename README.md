Project Overview
This C++ project implements a static array-based linked list system that simulates dynamic memory allocation using fixed-size array storage. The project demonstrates efficient memory management by maintaining both an active linked list and a free node pool within a single static array.

Project Structure
Array-Based-Linked-List/
├── nodePool.h          # Node storage pool management
├── ArrayBasedList.h    # Array-based linked list implementation
├── tester.cpp          # Interactive test program
└── README.md           # This documentation

Technical Implementation
Part 1: Node Management System (nodePool.h)
-Core Components:

Node Structure: Each node contains data storage and an integer link to the next node

Storage Pool: Fixed-size array (default N=10) serving as static memory

Free List Management: Linked list of available nodes for efficient allocation

-Key Functions:

initializePool(): Sets up all nodes in the free list

acquireNode(): Allocates a node from the free pool

releaseNode(int index): Returns a node to the free pool

NULL Representation: Uses -1 to indicate null/non-existent locations

Part 2: Array-Based List Class (ArrayBasedList.h)
-Class Features:

Uses integer indices instead of pointer addresses
All operations utilize the node pool management system
Proper memory cleanup via destructor


-Implemented Operations:

Constructors/Destructor: Proper initialization and cleanup
Assignment Operator: Deep copy implementation
Insertion: Places data at specified positions
Deletion: Removes nodes and returns them to free pool
Searching: Finds data and returns its position
Traversal: Displays list contents in order
Empty Check: Determines if list contains elements

Part 3: Interactive Tester (tester.cpp)
-Features:
Menu-driven interface for list operations
Real-time display of:
Active list contents
Free node count
Storage pool status
Visual representation of array indices and links
Error handling for edge cases

How It Works
Storage Representation
The system uses a single static array divided into:
  Active List: Nodes currently storing data
  Free List: Available nodes for allocation
 

Memory Allocation Process
Initialization: All nodes linked in free list: 0→1→2→3→4→5→6→7→8→9→-1
Allocation: acquireNode() removes first node from free list
Deallocation: releaseNode() adds node back to beginning of free list

Compilation & Usage
Compilation
-bash
  g++ -o array_list tester.cpp -std=c++11
  ./array_list

Sample Operations
=== Array-Based Linked List Manager ===
1. Insert element
2. Delete element
3. Search element
4. Display list
5. Show free nodes
6. Exit

Key Features
✅ Static Memory Allocation: No dynamic new/delete operations

✅ Efficient Reuse: Constant-time node allocation/deallocation

✅ Memory Safety: All nodes pre-allocated, no memory leaks

✅ Educational Value: Demonstrates linked list fundamentals

✅ Robust Testing: Comprehensive interactive tester

Educational Value
This project illustrates:
  How linked lists can be implemented without pointers
  Memory pool management techniques
  The relationship between logical structure and physical storage
  Efficient algorithms for list operations using indices

Files Description
nodePool.h - Core memory management system
ArrayBasedList.h - Complete linked list implementation
tester.cpp - User interface and demonstration program

Author
Dalya El-Samad - Data Structures Project

Academic Context
This project was developed as part of a Data Structures course to demonstrate understanding of:

Linked list data structures
Memory management techniques
Array-based data structure implementations
Template programming in C++
