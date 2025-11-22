# Java Programming Notes

## Core Java Concepts

### Development Environment
- **JVM (Java Virtual Machine)**: Software layer enabling Java programs to run on any device/OS
- **JDK (Java Development Kit)**: Complete software package for developing Java applications
- **IDEs**:
  - Replit - Online IDE
  - Eclipse - IDE primarily for Java development

### Basic Programming
- **Java Statements**: Instructions that tell the programming language what to do
- **Assignment Statement**: Assigns a value to a variable
- **Compiler**: Program that converts code to make it readable to a computer
- **Main Method**: Entry point of Java program where execution starts
  ```java
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
  ```

### Data Types & Variables
- **double**: Data type for storing decimal numbers
  ```java
  double price = 19.99;
  ```

### Methods
- **Java Methods**: Blocks of code that perform tasks and can be used by other parts of a program
- **Function Syntax**:
  ```java
  <Access modifier> <keyword> <return type> <method name>(<parameters>) {
    <body>
  }
  ```

### Access Modifiers
- **public**: Accessible anywhere
- **private**: Only accessible within the same class
- **static**: Belongs to class, not objects
- **abstract**: Has no body, must be implemented by subclass
- **void**: No return value

### Object-Oriented Programming (OOP)
- **Instance/Object**: Gives a class its data
- **Inheritance**: When a subclass inherits methods from a parent class
- **Encapsulation**: Protecting data
- **Polymorphism**: Same thing can have different meanings

#### Inheritance Keywords
- **extend**: Used when one class inherits from another class
- **implement**: Used when a class follows the rules of an interface
- **interface**: Mix of polymorphism and abstraction

#### Nested Classes
- **Local Class**: Class declared inside a method
- **Static Nested Class**: Class inside another class that doesn't depend on outer class's object
- **Non-static Class**: Plain nested class
- **Nested Static Class**: Cannot directly access variables in outer class, needs instance reference

### OOP Principles
- **Representational Independence**: Should do what it represents (time function should do time-like things)

## Data Structures

### Linked Lists
- **Singly Linked List**: Can go from head to tail but not back and forth
- **Doubly Linked List**: Can go back and forth between nodes
- **Circularly Linked List**: Can go from head to tail and tail to head
- **Positional List**: Technique similar to doubly linked list but more abstract

### Arrays & Collections
- **Deep Copy**: Creates whole new array with same contents
- **Shallow Copy**: Copies reference of existing array (both objects share it)
- **Shadowing**: Local variable hides another variable with same name from outer scope

#### Set Types
- **Hash Set**: Array with no duplicates, unordered elements
- **Tree Set**: Similar to hash set but elements automatically sorted

#### Collection Framework
Group of interfaces and classes for storing, organizing, and managing data efficiently like a toolbox of ready-made data structures

### Queues & Stacks
- **Stack**: Array working like stack of plates (LIFO - Last In First Out)
- **Queue**: Uses FIFO (First In First Out)
- **Deque**: Can add/remove from both ends, acts as FIFO or LIFO

#### Queue Operations
- **add**: Adds item to end (throws exception if no room)
- **element**: Retrieves front item (not removed)
- **offer**: Adds item to end (no exception if no room)
- **peek**: Retrieves front item (not removed, returns null if empty)
- **poll**: Retrieves and removes front item (returns null if empty)
- **remove**: Retrieves and removes front item (returns nothing if empty)

### Trees

#### Binary Trees
- **Binary Trees**: Each node has at most two children (left and right references) and data element
- **Root Node**: Topmost node in tree
- **Leaf Node**: Node with no children

#### Tree Types
- **Full Binary Tree**: Every non-leaf node has 2 child nodes
- **Complete Binary Tree**: All levels filled except possibly last, nodes filled as far left as possible
- **Perfect Binary Tree**: All nodes have two children, all leaves at same level

#### Tree Traversal
**4 Types of Traversal Order:**
- **Preorder**: Root → Left → Right
- **Inorder**: Left → Root → Right
- **Postorder**: Left → Right → Root

#### Specialized Trees
- **Binary Search Tree**: Each node has at most 2 children, left child smaller, right child larger
- **AVL Trees**: Self-balancing BST where left/right subtrees differ in height by at most 1
- **Splay Tree**: Self-adjusting BST that moves recently accessed elements closer to root
- **Multiway Search Trees**: Balanced tree with all leaves at same depth (B-tree of order four)

#### AVL Rotations
**4 Types of Rotations:**
1. **LL (Left-Left)**: Node added to left of left child, fixed by right rotation
2. **RR (Right-Right)**: Node added to right of right child, fixed by left rotation
3. **LR (Left-Right)**: Node added to right of left child, fixed by left-right rotation (2 steps)
4. **RL (Right-Left)**: Node added to left of right child, fixed by right-left rotation (2 steps)

#### Splay Operations
- **Zig**: Node's parent is root, single rotation brings node to root
- **Zig-Zag**: Node is child and parent is right node (or vice versa)
- **Zig-Zig**: Node and parent are both left/right children, two rotations in same direction

### Hash Tables
- **Hash Table**: Data structure storing data as key-value pairs
- **Hash Key**: Unique name/label to store and find value
- **Hash Function**: Converts key into number (hash code)
- **Collision**: When 2 keys get same hash position
- **Open Addressing**: Finds empty slot in table to store new key instead of chaining

#### Hash Table States
- **Empty**: Slot never used
- **Occupied**: Slot currently stores key-value pairs
- **Deleted**: Slot used to have key but was removed

#### Collision Resolution
- **Linear Probing**: Move 1 step at a time
- **Quadratic Probing**: Jump by squares (power of 2)
- **Double Hashing**: Use 2nd hash function: (h1 + i * h2) % n
- **Chaining**: Store items in linked list at same hash index
- **Robin Hood Hashing**: Evens out probe distances by letting new keys "steal" slots
- **Modular Hashing**: index = hash(key) % tableSize

#### Hash Metrics
- **Probe Counts**: Number of attempts to find empty slot or key
- **Clustering**: Many keys stored close together forming groups

### Priority Queues & Heaps
- **Priority Queue**: Queue where elements processed by priority, not order added
- **Heap**: Binary tree where parent always smaller/larger than children
- **Min-Heap**: Parent always smaller than children
- **Max-Heap**: Parent always larger than children

### Interfaces
- **Serializable**: Interface allowing object conversion to bytes for saving/networking
- **Natural Order**: Default sorting order (ascending for numbers, A-Z for strings)

### String Searching
- **Trie**: Tree structure storing strings efficiently by sharing common prefixes
- **Standard Trie**: Each node represents character, shares prefixes, marks end words
- **Compressed Trie**: Stores character sequences in single node, reduces memory usage
- **Lambda**: Short anonymous function passed around for functional interfaces

## Algorithms & Analysis

### Algorithm Complexity
**7 Experimental Functions:**
1. **O(1) (Constant)**: Time doesn't depend on input size (array access, basic arithmetic)
2. **O(log n) (Logarithmic)**: Time grows slowly (binary search)
3. **O(n) (Linear)**: Time grows proportionally (simple for-loop)
4. **O(n log n) (Linearithmic)**: Slightly faster than quadratic (efficient sorting)
5. **O(n²) (Quadratic)**: Time grows very quickly (nested loop)
6. **O(n³) (Cubic)**: Time grows extremely fast (3-level loops)
7. **O(2^n) (Exponential)**: Time doubles with extra input (recursive fibonacci)

### Searching Algorithms
- **Search Algorithm**: Method to find specific item within collection
- **Binary Search**: Efficient search in sorted arrays
- **Organ-Pipe Search**: Arranges data so frequently searched items are near center
- **External Searching**: Searching data outside main memory (too large for RAM)

#### Binary Search Tree Operations
**Adding:**
1. Start from root
2. If new value < current node → go left
3. If new value > current node → go right
4. If spot empty → insert

**Searching:**
1. Start at root
2. Compare search value with current node
   - Smaller → go left
   - Larger → go right
   - Equal → found
3. Stop when found or reach null

**Deletion:**
1. Node has no children → just delete
2. Node has one child → replace with child
3. Node has two children:
   - Find inorder successor (smallest in right subtree)
   - Replace node's value with successor's value
   - Delete successor node

### Primality Testing
- **Primality Testing**: Determining if number (n) is prime
- **Deterministic**: Always gives correct answer
- **Probabilistic Methods**: Fast, almost always correct but not guaranteed
- **Sieve of Eratosthenes**: Finds all primes up to n, 100% accurate
- **Fermat's Little Theorem**: Primality test method
- **Miller-Rabin**: Probabilistic primality test
- **Coprime**: Numbers with greatest common divisor of 1

### Sorting Algorithms
- **Bubble Sort**: Compares neighbors and swaps until sorted
- **Selection Sort**: Picks minimum from unsorted part and moves to sorted part
- **Merge Sort**: Splits array, sorts halves, then merges
- **Quick Sort**: Picks pivot, splits array (smaller left, larger right)
- **Insertion Sort**: Starts from 2nd element, compares with previous, shifts larger elements right
- **Partition-Exchange Sort**: Another name for quick sort

#### Specialized Searching
- **Boyer-Moore Algorithm**: Fast string search comparing from end, uses mismatch rules
- **Knuth-Morris-Pratt (KMP)**: Searches pattern using LPS to avoid re-checking after mismatches
- **Longest Proper Prefix Array**: Tells KMP how much pattern repeated for skipping
- **Brute-Force Algorithm**: Checks all possible solutions

### Graph Algorithms
- **Greedy Algorithm**: Solves problems by choosing best option at each step
- **Graph Theory**: Study of graphs
- **Search Trees**: Data structures for efficient searching, insertion, deletion

#### Graph Components
- **Vertices**: Nodes in graph
- **Isolated Vertex**: Vertex with no connections
- **Adjacent Vertices**: Connected vertices next to each other
- **Degree of Vertex**: Number of lines connected to vertex
- **Even Vertex**: Even number of connections
- **Odd Vertex**: Odd number of connections
- **Edges**: Lines in graph
- **Multiple Edges**: Lines connecting same vertices
- **Adjacent Edges**: Edges next to each other
- **Path**: Multiple edges
- **Length of Path**: Number of edges taken

#### Graph Types
- **Connected Graph**: All vertices connected together
- **Disconnected Graph**: Not all vertices connected
- **Components**: Subgraph
- **Bridge**: Connection between two subgraphs
- **Loops**: Edge connecting vertex to itself
- **Simple Graph**: No special connections, no direction or weights
- **Weighted Graph**: Each edge has weight/cost
- **Directed Graph**: Edges have direction (arrows)
- **Undirected Graph**: Edges have no direction (both ways)
- **Null Graph**: Empty graph with no edges
- **Bipartite Graph**: Can be split into two sets, edges only between sets
- **Multi-graph**: Multiple edges between vertices or loops
- **Planar Graph**: Can be drawn without edge crossings
- **Nonplanar Graph**: Cannot be drawn without crossings
- **Cyclic Graph**: Contains path from node back to itself
- **Acyclic Graph**: Absolutely no cycles
- **Dense Graph**: Almost every node connected to many others
- **Sparse Graph**: Most nodes NOT connected to many others

#### Graph Representations
- **Adjacency Matrix**: 2D table showing all connections between vertices
- **Adjacency List**: List storing each vertex and its connected vertices

#### Pathfinding
- **Dijkstra's Algorithm**: Finds shortest distance from one node to all other connected nodes (non-negative weights only)

**Dijkstra Algorithm Steps:**
1. Start at source vertex
2. Set its distance to 0, all others to infinity
3. Repeatedly choose closest unvisited vertex
4. Update (relax) distances to neighbors if shorter path found
5. Mark vertex as visited
6. Continue until all vertices visited

## Memory Management

### Memory Types
- **Memory Management**: Process of allocating memory to new objects and deallocating unused objects
- **Stack Memory**: Temporary memory for method execution and local variables, cleaned automatically
- **Heap Memory**: Where Java puts objects and arrays, managed by garbage collector
- **Garbage Collector**: Automatic system deleting unused objects from heap
- **Mark and Sweep Algorithm**: 2-step process to remove unused objects
  1. Mark phase: Find objects still in use
  2. Sweep phase: Remove all unmarked objects

### Caching
- **Cache Memory**: Ultra-fast memory storing data CPU needs soon
- **Web Cache**: Stored website data for faster page loading
- **CPU Cache**: Very fast memory reducing waiting time for frequently used data
- **Cache Hit**: CPU finds data in cache instead of slower RAM
- **Cache Miss**: CPU doesn't find data in cache, must fetch from RAM
- **Multi-level Caches**: Multiple cache layers (L1, L2, L3)
  - **L1**: Fastest but smallest, closest to CPU cores
  - **L2**: Slower than L1 but larger, can be private or shared
  - **L3**: Slowest but largest, shared by all CPU cores

### External Memory
- **External Searching**: Searching data outside main memory (hard disk/SSD) when too large for RAM
- **B-trees**: Special balanced search tree designed for external memory
- **Internal Memory**: Primary memory directly accessible by CPU
- **External Memory**: Secondary storage for permanent/large data storage
- **Internal Sorting**: All data fits into main memory
- **External Memory Sorting**: Data too large for main memory
- **Multi-way Merging**: Technique for external sorting

## Programming Process

### Software Development Steps
1. Understand the problem you're trying to solve
2. Design a solution
3. Draw a flow chart
4. Write pseudo-code
5. Write code
6. Test and debug
7. Test with real-world users
8. Release program
9. Iterate steps for next version

### Common Issues
- **Off by One**: Error when loop or calculation goes one step too far or short
- **Indefinite Loop**: Loop that keeps running until condition becomes false
- **Definite Loop**: Repeats specific number of times

### Key Concepts
- **Immutable**: Cannot be changed once created