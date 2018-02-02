### Print Common Values of Two Arrays

*Dawei Huang*.

Given two sorted arrays, print the values common to both arrays.

#### Example

Input:
```
0 1 3 8
0 3 7 8 11 13
```

Output:
```
0 3 8
```

#### Solution

```cpp
#include <iostream>

void printCommonValues(int* arr1, int* arr2, int len1, int len2) {
    for (int i = 0, j = 0; i < len1 &&  j < len2;) {
        if (arr1[i] == arr2[j]) {
            std::cout << arr1[i];
            i++;
            j++;
        } else {
            if (arr1[i] > arr2[j]) {
                j++;
            } else {
                i++;
            }
        }
    }
}
```

---

### Erase Even Strings

*Contributed by Jamie Yu*.

Given a list of strings, erase the even sized strings and return the number of strings erased.

#### Example

`std::list<string> professors = {"smallberg", "nachenberg", "eggert", "reinmann"};`

`eraseEven(professors)` should erase nachenberg, eggert, and reinmann and return 3

#### Solution

```cpp
//
//  main.cpp
//
//  Created by Jamie Yu on 5/26/17.
//  Copyright © 2017 Jamie Yu. All rights reserved.
////
//
#include <iostream>
#include <string>
#include <list>
using namespace std;

int eraseEven(list<string>& li) {
    int total = 0;
    list<string>::iterator i;
    for (i = li.begin(); i != li.end(); ) {
        if (((*i).size() % 2) == 0) {
            total++;
            i = li.erase(i);
        } else {
            i++;
        }
    }
    return total;
}

int main(){
    list<string> professors = {"smallberg", "nachenberg", "eggert", "reinmann"};
    cout << eraseEven(professors) << endl; //should print 3
    return 0;
}
```

---

### Determine Big-O Notation

*Contributed by Timothy Margono*.

Consider the following code snippets. Determine the big-O notation for each snippet. Assume that all variables have been properly initialized.

1.
```cpp
for (int i = 0; i < n; i++)
    for (int j = 0; j < n * n; j++)
        count++;
```
     
2.
```
for (int i = 0; i < n; i++)
    sum++;
for (int i = 0; i < n * n; i++)
    sum++;
```

3.     
```
for (int i = 0 ; i < n * n; i++)
    sum++;
for (int i = 0 ; i < q * q ; i++)
    sum++;
```

#### Solution

1. O(n^3)

The outer loop runs n times, and the inner loop runs n^2 times. Total is O(n * n^2) = O(n^3).

2. O(n^2)

The first loop is O(n) and the second loop is O(n^2). However, ignore the first loop because we only consider the highest order term.

3. O(n^2 + q^2)

The different variables n and q must be taken into account when calculating the big-o notation. The first loop runs n^2 times, and the second loop runs q^2 times--for a total of O(n^2 + q^2).

---

### Count Nodes Recursively

*Contributed by Dharma Naidu*.

Given this Node struct, and the head node `*head`, write a recursive program that counts the number of nodes in the list. Assume that there is no empty head node, and you are given a pointer to the first node.

#### Solution

```cpp
#include <stdio.h>
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *next;
};

int countNodes(Node *n) {
    if (n == nullptr)
        return 0;
    return 1 + countNodes(n->next);
}

int main(){
    Node* head = new Node;
    Node* other = new Node;
    head->data = 5;
    head->next = other;
    other->data = 7;
    
    cout << countNodes(head) << endl; //should print 2
    return 0;
}
```

---

### What's That (Semi-Sorted) Output?

*Contributed by Brian Raymond*.

You're trying to get hired at a new company but the recruiter is first giving you a little test. Given the following mysterySort function, determine what the order of the variables in the sortme array would be after two passes through the outermost while loop.

```cpp
#include <iostream>

using namespace std;

void mysterySort(int *x, int y) {
  int foo = y / 2;
  while (foo > 0) {
    int* bar = x + foo;
    while ((bar - x) < y) {
      if (*bar < *(bar - foo)) {
      int* foobar = bar;
      while (*foobar < *(foobar - foo)) {
        char temp = *foobar;
        *foobar = *(foobar - foo);
        *(foobar - foo) = temp;
        foobar -= foo;
        }
      }
      bar += 1;
    }
    foo /= 2;
  }
}

int main() {
  int sortme[] = { 63, 92, 38, 84, 12, 50, 29, 9, 72 };
  mysterySort(&sortme[0], 9);
}
```

#### Solution

`[12, 9, 29, 50, 38, 84, 63, 92, 72]`

This problem can be solved two ways, either by recognizing that the function is a slightly modified version of bubble sort or by stepping through the function oneself, line by line.

For those who recognize that the function is similar to bubblesort, here are the following differences which must be observed to get the correct answer.

1. Rather than compare neighboring indices in the unsorted array, this function compares indices which are bar spots away starting from the bar'th index.

2. After every loop this jump of size bar is halved. 

3. Rather than looping until no two indices have to be swapped, this function goes through one pass of the array for each distinct value of bar.

4. Whenever the value x at an index i is less than the value y at index (i - bar), that value x is continually swapped with the newest y until it is greater than or equal to the new value of y at (new i - bar).

---

### Recursively replace a certain character in a string

*Contributed by Garvit Pugalia*.

Write a recursive function `void replace(char* word, char from, char to)` to recursively traverse through the string `word` and replace all occurrences of the character `from` to the character `to`. 

#### Example

Input: `"There is a small brick house down the road", 'a', 'b'`

Output: `"There is b smbll brick house down the robd"`

#### Solution

```cpp
void replace(char* word, char from, char to) {
    if (*word == '\0')
        return;
    if (*word == from)
        *word = to;
    replace(word + 1, from, to);
}
```

---

### Verify that a binary tree is a binary search tree (BST).

*Contributed by Sam Rubenacker*.

Verify that a binary tree is a binary search tree (BST), i.e., all the nodes follow the rules of a binary search tree. Nodes with values smaller than the current node are in the left branch, and nodes with values greater than the current node are in the right branch.

#### Solution

The solution relies on the properties of an in-order traversal of the binary tree.  If the binary tree is in fact a binary search tree, the in-order traversal will traverse the values in an increasing/sorted fashion.

```cpp
// Verify that a binary search tree is in the correct order

struct Node {
    int val;
    Node *left;
    Node *right;
}

int previous_node_value = INT_MIN;

// perform an in order traversal, 
// checking if the current node is greater than the previously visited node

bool verify_bst(Node *root) {
    // in order traversal processes the left node, the current node,
    // and then the right node in that order
    if (root)     {
        // check the left node
        if (!verify_bst(root->left))
            return false;

        // check if the current node is greater than the previous node
        if (root->val < prev)
            return false;

        // update the previously visited node value
        prev = root->val;

        // check the right node
        return verify_bst(root->right);
    }

    return true;
}
```

---

### Reverse/Invert a Binary Search Tree

*Contributed by Cody Ley-Han*.

Given a pointer to the head of a binary search tree, adjust the tree so that it now has values less than itself to the right, and values greater than itself to the left.

#### Example

Input:
```
         10
        /   \
      /       \
    6          17  
   / \         / \
  /   \       /    \
4     9    15    25
```

Output:
```
            10
        /        \
       /          \
     17            6  
    /  \          / \
   /    \        /   \
 25     15      9     4
```

#### Solution

The first step to solve this problem is to realize that each node just has to
swap its children in order for the BST to meet the requirements of the problem.

This can be done in two ways, recursively and iteratively. The recursive solution
is much easier to reason about.

```cpp
#include <queue>

using namespace std;

struct Node {
    int m_data;
    Node* m_left;
    Node* m_right;
};

void reverseTreeRecur(Node* p) {
    // Base case
    if (p == nullptr) {
        return;
    }

    // Store the left pointer in a temp variable
    Node* temp = p->m_left;

    // Swap the pointers at this level
    p->m_left = p->m_right;
    p->m_right = temp;

    // Recursively call this function for the next level in the tree
    reverseTreeRecur(p->m_left);
    reverseTreeRecur(p->m_right);
}

void reverseTreeIter(Node* root) {
    // create a queue to keep track of nodes to reverse
    queue<Node*> q;

    // attempt to push the root onto the queue
    if (root != nullptr) {
        q.push(root);
    }

    // keep swapping nodes while the queue is not empty
    while (!q.empty()) {
        // Dequeue the first node
        Node* n = q.front();
        q.pop();

        // add the nodes children to the queue
        if (n->m_left != nullptr) {
            q.push(n->m_left);
        }

        if (n->m_right != nullptr) {
            q.push(n->m_right);
        }

        // Store the left pointer in a temp variable
        Node* temp = n->m_left;

        // Swap the pointers at this level
        n->m_left = n->m_right;
        n->m_right = temp;
    }
}
```

---

### Intersection of Two Singly Linked List

*Contributed by Jennifer Xu*.

Given the heads of 2 singly linked lists, find the address of the node where they intersect (if they intersect).

#### Example

Sample Linked List:
```
first list: 1->3->5->4->8->9->NULL
second list: 2->6->8->9->NULL
```
Point of intersection: 8 (numbers represent addresses)

#### Solution

There are many possible solutions, but below is a solution that does this task in O(n) time. It only requires traversing through each linked list twice. The key is to find the difference in length between the two lists and then traversing through both lists simultaneously, checking the addresses of the nodes as you go.

```cpp
#include <iostream>
using namespace std;

struct Node {
    int val;
    Node *next;
};

int main() {
  Node* intersect = NULL;

  // first linked list
  Node a, b, c, d, e, f, g, h;
  a.next = &b;
  b.next = &c;
  c.next = &d;
  d.next = &e;
  e.next = &f;
  f.next = &g;
  g.next = &h;
  h.next = NULL;
  Node* first_head = &a;

      // second linked list
  Node first, second, third, fourth, fifth;
  first.next = &second;
  second.next = &third;
  third.next = &fourth;
  fourth.next = &fifth;
  fifth.next = NULL;
  Node* second_head = &first;

  Node* temp;

  temp = first_head;
  int numNodes1 = 0;

  // count the number of nodes in first linked list
  while (temp != NULL) {
    numNodes1++;
    temp = temp->next;
  }
  temp = second_head;
  int numNodes2 = 0;

  // count the number of nodes in second linked list
  while (temp != NULL) {
    numNodes2++;
    temp = temp->next;
  }

  Node* n1 = first_head;
  Node* n2 = second_head;

  // make n1 and n2 pointers start at the same distance from the end of both linked lists
  if (numNodes1 >= numNodes2) {
    for (int i = 0; i < (numNodes1-numNodes2); i++) {
        n1 = n1->next;
    }
  } else {
    for (int i = 0; i < (numNodes2-numNodes1); i++) {
        n2 = n2->next;
    }
  }

  // traverse through both lists simultaneously until you find the same node
  while (n2 != NULL) {
    if (n1 == n2) {
      intersect = n1;
      break;
    }
    n1 = n1->next;
    n2 = n2->next;
  }

  // prints out address of the intersection node, or 0x0 if no such intersection exists
  cout << intersect << endl;
}
```

---

### Reverse a Singly Linked List

*Contributed by Nathan Smith*.

Basically the title. You're given a linked list of `Node`s (defined below). Write a function that takes in a pointer to a `Node` (more arguments are also okay), reverses the singlely linked list, and returns a `Node` pointer to the new head of the linked list. This can be done either recursively and iteratively.

```cpp
struct Node {
  int value;
  Node *next;
};
```

#### Solution

Recursively: (Note how we need an extra argument for the previous Node.)

```cpp
Node* reverse(Node *ptr, Node *prev = nullptr) {
  Node *tmp;
  if (ptr -> next == nullptr) {
    ptr -> next = prev;
    return ptr;
  } else {
    tmp = reverse(ptr -> next, ptr);
    ptr -> next = prev;
    return tmp;
  }
}
```

Iteratively:

```cpp
Node* reverse(Node *ptr) {
  Node *tmp;
  Node *prev = nullptr;
  while (ptr != nullptr) {
    tmp = ptr -> next;
    ptr -> next = prev;
    prev = ptr;
  }
  return prev;
}
```

---

### Reshape a 2-D Vector

*Contributed by Zhiyuan Yang*.

Implement a function that takes a 2-d vector and the new row and column length as input, and return a reshaped new vector of the given size. All elements should not be modified.

#### Example

Input: `vector<vector<int>> matrix = {{1, 2, 3}, {4, 5, 6}}, int r = 3, int c = 2`
output: `vector<vector<int>> new_matrix = {{1, 2}, {3, 4}, {5, 6}}` 

#### Solution

```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;

vector<vector<int>> vectorReshape(vector<vector<int>>& nums, int r, int c) {
    int col_len = nums[0].size();  // column length for the old 2d vector
    int row_len = nums.size();
    if (col_len * row_len != r*c)
        return nums;  // check for size mismatch
    vector<vector<int>> res(r, vector<int>(c, 0));
    for (int i = 0; i != row_len; i++)
        for (int j =0; j != col_len; j++) {
            int cur = i*col_len + j;
            res[cur/c][cur%c] = nums[i][j];
        }
    return res;
}
```

---

### Recursive way to find whether an element is in an array or not

*Contributed by Koyoshi Shindo*.

Use recursion to implement the method `isInArray(int element, int array[], int n)`.  It returns `true` if `element` is in `array` , returns `false` otherwise. In the first call of `isInArray()` , `n`  is the size of the array.

Loops such as while loop, for loop, and do...while loop are not allowed.

#### Example

```cpp
int foo[5] = {16, 2, 3, 4, 5};
int bar[5] = {4, 1, 3, 15, 1};

isInArray(3, foo, 5); // returns true because 3 is in foo
isInArray(2, bar, 5); // returns false because 2 is not in bar
```

#### Solution

```cpp
bool isInArray(int element, int array[], int n) {
    if (n < 1) return false;
    if (array[n - 1] == element) return true;
    return isInArray(element, array, n - 1);
}
```

---

### Recursion to reverse words in C string

*Contributed by Jonathan Chon*.

Asks students to write a function that takes a c string as input, reverses the words, and prints the reversed cstring.

#### Example

Input: Mom thinks I am cool
Output: cool am I thinks Mom

```cpp
#include <string>
#include <iostream>
using namespace std;

void reverse(char input[]) {
    int i = 0;
    string a;
    while (input[i] != '\0') {
        if (input[i] != ' ')
            a += input[i];
        if (input[i] == ' ') {
            reverse(input + i + 1);
            break;
        }
        i++;
    }
    cout << a << " ";
}
```

---

### Fast Exponential

*Contributed by Zhouheng Sun*.

#### Description

In CS31, you have probably written a program to calculate p^n for integers p and n. 

Using the powerful tool of recursion, can you implement a faster exponential algorithm using the following idea?

`2^5 = (2^2) * (2^2) * 2 = 4 * 4 * 2 = 32`

`2^2 = (2^1) * (2^1) = 2 * 2 = 4`

You may stop at `2^0` and `2^1`. 

You will receive two "int" type positive integers, p and n. Please print the result of `(p ^ n) % N`. (N = 10007)

#### Example I/O

p = 2, n = 1000000, result = 4316

p = 7, n = 1234567, result = 1697

#### Solution

```
const int N = 10007;
int FastExp(int p, int n) {
  if (n == 0) return 1;
  if (n == 1) return p;
  int result = FastExp(p, n/2) % N;
  if (n % 2 == 1) {
    return result * result * p % N;
  } else {
    return result * result % N;
  }
}
```

---

### Merging Arrays for Schmoogle

*Contributed by Douglas Wong*.

You are working at the company Schmoogle and want to combine an unsorted array with m elements and a sorted array with n elements into a single sorted array. If n grows O(m^2) then what is a more efficient way to produce the sorted array than to just combine the two arrays and sort the result? What is the asymptotic runtime of the bruteforce algorithm in terms of m? What is the asymptotic runtime of your more efficient solution in terms of m?

Your solution function has the signature:

`void solution(int[] sorted, int sorted_size, int[] unsorted, int unsorted_size, int[] result)`

And you are allowed to call the O(n*log(n)) sorting function:

`void mergeSort(int arr[], int start_index, int end_index)`

#### Solution

The bruteforce solution is `O((m+n)*log(m+n))` which is `O((m+m^2)*log(m+m^2)) = O((m^2)*2log(m)) = O(m^2*log(m))`

A more efficient solution would be to sort the unsorted array then combine them in O(m+n) time
This takes `O(m*log(m) + (m+n)) = O(m*log(m) + m^2) = O(m^2)`:

```
void solution(int sorted[], int sorted_size, int unsorted[], int unsorted_size, int result[]) {
    mergesort(unsorted, unsorted_size);
    // mergeSort(unsorted, 0, unsorted_size); // O(m*log(m))

    int j = 0;  // Index for where we are on the originally sorted array
    int k = 0;  // Index for where we are on the originally unsorted array
    int length = sorted_size + unsorted_size;  // Total length of the combined array

    for (int i = 0; i < length; i++) {   
        // Checks that j and k doesn't exceed length of the arrays they index
        // Otherwise picks the lower number between the two arrays 
        // and adds it to the end of the result array
        if (j < sorted_size && (k >= unsorted_size || sorted[j] < unsorted[k])) {
            result[i] = sorted[j];
            j++;
        } else {
            result[i] = unsorted[k];
            k++;
        }
    }
}
```

---

### Preorder Traversal

*Contributed by Colin Yang*.

Implement preorder traversal of binary tree with recursion. The definition of binary tree node and function prototype for `Preorder` is given below.

Consider first implement the function `PostOrder` with recursion, then implement it without recursion. For the no recursion version, what additional data structure will you need?

```cpp
struct Node {
  int val;
  Node *left;                 // left child
  Node *right;                // right child
};

void PreOrder(Node *root);
```

Hint: when implementing preorder traversal without recursion, consider using a stack.

#### Solution

One caveat for implement preorder traversal without recursion (with stack) is to push right child first, then left child.

```cpp
void PreOrder(Node *root) {
  if (root == nullptr) return;
  cout << root->val << endl;
  PreOrder(root->left);
  PreOrder(root->right);
}

void PreOrderNoRecur(Node *root) {
  if (root == nullptr) return;

  stack<Node*> st;
  st.push(root);
  while (!st.empty()) {
    Node *node = st.top();
    st.pop();

    if (node != nullptr) {
      cout << node->val << endl;

      // push stack in reverse order!!!
      st.push(node->right);
      st.push(node->left);
    }
  }
}
```

---

### Code Tracing With Stacks and Queues

*Contributed by Stephanie Tran*

What does the following code output? 

```cpp
using namespace std;
int main() {
  stack s;
  queue q;
  s.push(10);
  s.push(20);
  s.push(30);
  s.push(s.top());
  cout << s.top() << endl;
  s.pop();
  q.push(s.top());
  s.pop();
  q.push(30);
  q.push(20);
  q.push(10);
  cout << q.front() << endl;
  s.pop();
  q.push(s.top());
  cout << q.back() << endl;
  q.pop();
  cout << q.front() << endl;
  q.pop();
  s.pop();
  s.push(q.back());
  s.push(q.front());
  cout << s.top() << endl;
}
```

#### Solution

To figure out the resulting output, it’s best to draw out the contents of the stack and queue. It’s also important to remember that stacks run on a Last-In-First-Out (LIFO) basis, while queues are First-In-First-Out (FIFO). This means that when the function top() is called for stacks, the most recent item pushed onto the stack is being referenced. You can either assign the item stored in top() to a new variable or print out the value. Calling top(), however, does not pop or change the stack in anyway. For queues, the front of the stack refers to the oldest items while the back of the stack refers to the newest items. This is because the oldest items in the stack are the first to leave. Similarly to top(), calling front() or back() does not change the contents of the queue in anyway. The two function calls only allow you to look at the value of the item.

``` 30 30 30 10 30 20 ```

---

### Recursive at Least N

*Contributed by Xiang Chen*.

Write a recursive function atLeastN() that takes an array of ints of size *len* and returns true if the number passed in as *target* appears in the array at least *n* times, false otherwise. The function prototype is as follows:

```cpp
bool atLeastN(int* arr, int len, int n, int target);
```

**RESTRICTIONS:** Your solution must use recursion in a useful way. In addition, your solution must not use the keywords *while*, *for*, or *goto*. You must not use global variables or variables declared with the keyword *static*, and you must not modify the function parameter lists. 

#### Example

The following skeleton code contains the function prototype as well as some test cases. Implement the function, keeping in mind the restrictions imposed above, then compile the entire code snippet to test your solution. 

```cpp
#include <iostream>
#include <cassert>

bool atLeastN(int* arr, int len, int n, int target) {
     // Your implementation here
     return false;
}

int main() {
  int arr[] = {8, 3, 2, 3, 3, 4, -2, 1};
  int arr2[] = {4, 3, 6, 4, 6, 0, 9, 2, 1, 33, 4};

  assert(atLeastN(arr, 8, 3, 3));
  assert(atLeastN(arr, 4, 2, 3));
  assert(atLeastN(arr, 0, 0, 9001));
  assert(atLeastN(arr, 8, 0, -221));
  assert(atLeastN(arr, 8, 1, -2));
  
  assert(atLeastN(arr2, 11, 3, 4));
  assert(atLeastN(arr2, 11, 1, 0));

  assert(!atLeastN(arr, 8, 4, 3));
  assert(!atLeastN(arr, 0, 2, 3));
  assert(!atLeastN(arr, 0, 99999999, 12));
  assert(!atLeastN(arr2, 11, 2, 0));
  assert(!atLeastN(arr2, 11, 1, 901));

  std::cout << "ALL TESTS PASSED" << std::endl;
}
```

#### Solution

```cpp
#include <iostream>
#include <cassert>

bool atLeastN(int* arr, int len, int n, int target) {
  if (n == 0) 
    return true;
  if (len <= 0)
    return false;
  if (arr[len-1] == target)
    return atLeastN(arr, len-1, n-1, target);
  else
    return atLeastN(arr, len-1, n, target);
}

int main() {
  int arr[] = {8, 3, 2, 3, 3, 4, -2, 1};
  int arr2[] = {4, 3, 6, 4, 6, 0, 9, 2, 1, 33, 4};

  assert(atLeastN(arr, 8, 3, 3));
  assert(atLeastN(arr, 4, 2, 3));
  assert(atLeastN(arr, 0, 0, 9001));
  assert(atLeastN(arr, 8, 0, -221));
  assert(atLeastN(arr, 8, 1, -2));
  
  assert(atLeastN(arr2, 11, 3, 4));
  assert(atLeastN(arr2, 11, 1, 0));

  assert(!atLeastN(arr, 8, 4, 3));
  assert(!atLeastN(arr, 0, 2, 3));
  assert(!atLeastN(arr, 0, 99999999, 12));
  assert(!atLeastN(arr2, 11, 2, 0));
  assert(!atLeastN(arr2, 11, 1, 901));

  std::cout << "ALL TESTS PASSED" << std::endl;
}
```

---

### Reversing STL Queue Elements

*Contributed by Michelle Duan*.

This problem challenges students to use what they know about STL containers to solve a problem--particularly the FIFO storage property of queues and the LIFO storage property of stacks--while restricting the types of containers that can be used to solve the problem. 

```cpp
/*

 Write a definition for the function reverseQueue
 that takes a STL queue filled with ints and returns a
 queue with all of the given queue elements stored in reverse.
 You are NOT allowed to use any STL container other than
 queues and stacks. You may assume that the correct libraries or 
 namespaces have been accounted for.
 
 */


```

#### Example

INPUT: queue with elements "0 5 12 7 8" stored in that order from the beginning of the queue

OUTPUT: queue with elements "8 7 12 5 0" stored in that order from the beginning of the queue

INPUT: queue with one element "5"

OUTPUT: queue with one element "5"

#### Solution

This is only one possible solution; variants may also be correct. The solution below first moves all of the given queue's elements into a stack. Since the stack is LIFO, it will store the last element of the queue at its top. When these elements are popped into another queue, they will be in the reverse order of what they were in the original queue. 

```
queue<int> reverseQueue(queue<int> givenQueue) {

int numberElements = givenQueue.size(); 

stack<int> reverser; 

for(int i = 0; i < numberElements; i++) {
   int currentElement = givenQueue.front(); 
   reverser.push(currentElement); 
   givenQueue.pop(); 
}

queue<int> reversedQueue; 

for(int i = 0; i < numberElements; i++) {
    int currentElement = reverser.top(); 
    reversedQueue.push(currentElement); 
    reverser.pop(); 
}
    
return reversedQueue; 

}
```

---

### HDLC Overhead

*Contributed by Nicole Wong*.

In computer networking, link layer data framing with the HDLC byte stuffing protocol uses a special byte, 01111110, to mark the beginning of a data frame. In order to avoid having this special byte appear in the data, we need to pad the data by inserting a zero after each set of five ones. These extra zeroes are considered overhead.

Write a function to recursively count the number of five consecutive 1's in a string, not including overlapping strings of ones. 

#### Example

`count_five_ones("01111110")` returns 1

#### Solution

```cpp
using namespace std;

int count_five_ones(string s) {
    if (s.length() < 5) {
        return 0;
    } else {
        if (s[0] == '1' && s[1] == '1' && s[2] == '1' && s[3] == '1' && s[4] == '1') {
            if (s.length() > 5)
                return 1 + count_five_ones(s.substr(5));
            else
                return 1;
        } else {
            return count_five_ones(s.substr(1));
        }   
    }
}

```

---

### Number of Containers

*Contributed by Anthony Xue*.

Implement a function `containers_needed` that must use recursion to determine the number of containers needed to store a number of items. The function will take the number of items needed to be packed into containers as the first parameter, and the number of items that can fit in a single container as the second parameter. When we are packing, we determine that we want to continually divide our items in half into smaller piles, until we create piles small enough to fit into a container. The function you implement should replicate this strategy. NOTE: this might not be the optimal number of containers.

#### Example

Given 14 items and boxes of size 1, output should be 14.

Given 34 items and boxes of size 5, output should be 8.

Given 1000 piles and boxes of size 7, output should be 232.

#### Solution

Our base case is when the number of items we are looking at is less than or equal to the container size. At this point, we know we only need one container, so we return 1. Otherwise, we divide our pile in half and recursively call on each half and return the containers needed for each half. Notice that dividing odd numbers will need to be accounted for.

```cpp
int containers_needed(int num_items, int box_size) {
    if (num_items <= box_size)
        return 1;
    
    int first_half = containers_needed(num_items/2, box_size);
    int second_half = containers_needed(num_items - (num_items/2), box_size);

    return first_half + second_half;
}
```

---

### Template

*Contributed by Xuening Wang.*

Given two iterators, return a set of elements that are larger than the average

```cpp
#include <iostream>
#include <cassert>
#include <vector>
#include <set>
#include <algorithm>
using namespace std;

template <typename ITER>
set<typename ITER::value_type> selectLargerThanAverage(ITER beg, ITER end){
    // hint: typename ITER::value_type is the type that the containter uses
    // e.g. if the parameter is a iterator of vector<double>, then
    // typename ITER::value_type d = 1.5
    // is the same as
    // double d = 1.5
    // CAUTION: don't fotget the "typename" add

    set<typename ITER::value_type> rst;
    // YOUR CODE HERE
    return rst;
}
void test_function(){
    vector<int> ivec{1, 3, 5, 7, 9, 2, 4, 6, 8, 10};
    auto iset = selectLargerThanAverage(ivec.begin(), ivec.end());
    assert(iset.size() == 5);
    assert(iset.find(7) != iset.end());
    cout << "Tests passed!!" << endl;
}
int main(){
    test_function();
    return 0;
}
```

#### Answer:

```cpp
set<typename ITER::value_type> selectLargerThanAverage(ITER beg, ITER end) {
    set<typename ITER::value_type> rst;
    // save all elements in a vector
    vector<typename ITER::value_type> all_elements;
    while(beg != end)
    {
        all_elements.push_back(*beg);
        ++beg;
    }
    // sort the vector in a reverse order
    sort(all_elements.rbegin(), all_elements.rend());
    // select the elements that are larger than average
    for(unsigned idx = 0; idx < all_elements.size()/2; ++idx){
        rst.insert(all_elements[idx]);
    }
    return rst;
}
```

---

### Finding pairs of integers that add to a given integer in O(n.logn)

*Contributed by Vishesh Sharma*.

Write a function `void PrintNums(int sum, int arr[], int arrsize)` that takes an integer array arr of size arrsize and prints all the unique pairs of integers that add up to the given sum. Your function must perform this task in O(n.logn). The printed pairs must not contain any duplicates i.e. two or more pairs 2,3 are not allowed. Lastly, the order of the integer pairs matters i.e. 1,5 is different from 5,1 and both must be printed.

#### Example

Example 1:
```
Input: sum = 6, arr[] = { 1, 2, 3, 3, 1, 5, 2, -1 , 7}, arrsize = 9
Output:
-1,7
1,5
3,3
5,1
7,-1
```

Example 2:
```
Input: sum = 6, arr[] = { 1, 2, 3, 1, 5, 2, -1 , 7}, arrsize = 8
Output:
-1,7
1,5
5,1
7,-1
```

Note that the pair 3,3 is included in the output of Example 1 but not in that of Example 2. Hence, each pair must contain a unique instance of that element.

#### Solution

This solution builds uses a map and a set to implement the required functionality. All the elements are stored in a set, which has O(logn) insert and search operations. The uniqueness of elements (i.e. if you have only one 3 in your array, you can't have a pair 3,3) is checked using the map of element to frequency. Map also has O(logn) insert and search operations.

```cpp
#include <iostream>
#include <set>
#include <map>
using namespace std;

void PrintNums(int sum, int arr[], int arrsize) {
    if (arrsize < 0)
        cout << "invalid size of array" << endl;

    set<int> database;  // keeps track of what elements we have seen so far
    map<int, int> frequency;  // keeps track of how many times each element is seen
                              // each element is the key and its frequency is the value

    for (int i = 0; i < arrsize; i++) {
        database.insert(arr[i]);

        map<int, int>::iterator it_freq = frequency.find(arr[i]);

        if (it_freq != frequency.end()) {
            frequency[arr[i]]++;  // if already exists, increment count
        } else {
            frequency.insert(pair<int, int>(arr[i], 1));  // doesn't exist, add the
                                                          // element with count 1
        }
    }

    set<int>::iterator it_dat = database.begin();

    while (it_dat != database.end()) {
        set<int>::iterator it_dat2 = database.find(sum - *it_dat);

        if (it_dat2 != database.end() && ((it_dat != it_dat2) || (frequency[*it_dat] > 1))) {
            cout << *it_dat << "," << *it_dat2 << endl;
        }

        it_dat++;
    }

    return;
}

void main() {
    // A simple test
    int arr[] = { 1, 2, 3, 1, 5, 2, -1 , 7};
    PrintNums(6, arr, 8);
    getchar();
}
```

---

### Implement and find big O for partition function

*Contributed by Danlin Xie*.

Implement the Partition function: `int Partition(int a[], int low, int high)` which uses the first item as the pivot value and moves less-than-or-equal items to the left and larger ones to the right. Swap function is provided. What is the big O for this function?

#### Solution

At each level, we do n operations, and we have log2(n) levels, so we get: n log2(n).

```cpp
int Partition(int a[], int low, int high) {
  int pi = low;
  int pivot = a[low];  
  do {
     while ( low <= high && a[low] <= pivot )
        low++;
     while ( a[high] > pivot )
        high--;
     if ( low < high )
        swap(a[low], a[high]);
  }while ( low < high );
  swap(a[pi], a[high]);
  pi = high;
  return(pi); 
}
```

---


### Recursive Palindrome

*Contributed by Anthony Nguyen*.

Write a recursive function that takes in a string as a parameter and returns true if the string is a Palindrome.
The function prototype is `bool isPalindrome(string str);`

#### Example

Example the input "racecar" should return true while "hello" should return false.

#### Solution

```cpp
#include <string>
#include <cassert>
using namespace std;

bool isPalindrome(string str) {
     int length = str.size();
     if (length <= 1) {
         return true;
     } else if (str[0] != str[length - 1]) {
         return false;
     } else {
         str = str.substr(1, length - 2);
         return isPalindrome(str);
     }
}
```

---

### Use recursion to find Greatest Common Divisor (GCD) of 2 numbers.

*Contributed by Simeng Pang*.

#### Example

input: 36, 60
output: 12

```cpp
#include <iostream>
using namespace std;

int hcf(int n1, int n2);

int main() {
  int n1, n2;

  cout << "Enter two positive integers: ";
  cin >> n1 >> n2;

  cout << "H.C.F of " << n1 << " & " <<  n2 << " is: " << hcf(n1, n2);

  return 0;
}

int hcf(int n1, int n2) {
  if (n2 != 0)
    return hcf(n2, n1 % n2);
  else 
    return n1;
}
```

---

### Permutation of Strings

*Contributed by Emily Chen*.

Write a recursive function to find out all the possible permutation of a string with unique characters (no duplicates of letters.)

#### Example

void permutations("upe");

should output:
```
upe
uep
pue
peu
eup
epu
```

#### Solution

If we only have one character -- a, then permutations (a) = a

If we have two characters -- b, permutations(ab) = ab, ba

Given these information, how do we count string with 3 characters -- abc. 

One way of counting is to put each letter in front, then attach all permutations of the rest 2 letters

So pick a as first letter, attach all permutations of bc:
    a -- abc acb
then pick b as first letter, attch all permutations of ac:
    b -- bac bca
then pick c as first letter, attch all permutations of ab:
    c -- cab cba

The solution code is doing the same thing. Lets look at 3 letters -- abc again:

Use for loop and pick "a" as first letter, save in prefix; now find all permutations of bc, we then pick b first and attach that to prefix. now when we go in to for loop again and theres only c left. prefix is then abc and we output that. Whenever the new str is empty, the prefix contains a complete string.

```cpp
#include <iostream>
#include <string>
using namespace std;

void sub_perm(string str, string prefix) {
    int len = str.length();
    
    // base case
    
    if (len == 0) {
        cout << prefix << endl;
    }
    
    for (int i = 0 ; i < len; i ++) {
        string prev = str.substr(0, i);
        string after = str.substr(i+1, len);
        char cur = str[i];
        sub_perm(prev+after, prefix + cur);
    }
}
void permutations(string str) {
    sub_perm(str, "");
}

```
