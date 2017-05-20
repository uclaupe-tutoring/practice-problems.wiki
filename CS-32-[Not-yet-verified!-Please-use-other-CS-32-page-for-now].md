### Find Single Number

*Contributed by Gopi Suresh*.

Given an vector of integers, every element appears twice except for one. Find that single one. Write a function `singleNumbers(const vector<int> &vec)` that solves this problem in O(n) time complexity.

#### Example

```cpp
int main() {
    int nums[] = {1, 3, 2, 1, 2};
    vector<int> n(nums, nums + sizeof(nums) / sizeof(int));
    cout << singleNumber(n)<< endl;   
}
```
The above code prints out `3`.

#### Solution

For a challenge, think of a way to solve this without using extra memory.

```cpp
#include <unordered_set>
#include <vector>
#include <iostream>

using namespace std;

int singleNumber(const vector<int> &vec) {
    unordered_set<int> s;
    for (int i = 0; i < vec.size(); i++) {
        if (s.find(vec[i]) != s.end()) {
            s.erase(vec[i]);
        } else {
            s.insert(vec[i]);
        }
    }
    return *s.begin();
}

int main() {
    int nums[] = {1, 3, 2, 1, 2};
    vector<int> n(nums, nums + sizeof(nums) / sizeof(int));
    cout << singleNumber(n);   
}
```

---
### Recursive binary search on an array
*Contributed by Robert Zalog*

Implement the function provided by the following function header:

`int findNum(int *nums, int n, int num);`,

which returns the index of a given number `num` in a __sorted__ (in ascending order) array `nums` of length `n`. Your function must not use a `for` loop and must utilize a recursive function call. In addition, your algorithm must run in `O(log n)` time complexity. You can assume that the specified value will always be found in the array (e.g., function caller will not ask you to look for 3 in an array that does not contain a 3).

_Hint:_

You might want to use a helper function that takes a `start` and an `end` parameter instead of just `n`.

#### Example

Example function call:

```cpp
int nums[6] = {1, 2, 4, 8, 10, 18};
findNum(nums, 0, 8); // returns 3
```

#### Solution 

```cpp
int findNumHelper(int *, int, int, int);

int findNum(int *nums, int n, int num)
{
	return findNumHelper(nums, 0, n, num);
}

int findNumHelper(int *nums, int start, int end, int num)
{
	int test = start + (end - start) / 2;
	if (nums[test] == num) {
		return test;
	}
	if (nums[test] > num) {
		return findNumHelper(nums, start, test, num);
	}
	if (nums[test] < num) {
		return findNumHelper(nums, test+1, end, num);
	}
}
``` 

---
### Counting Leaves

*Contributed by Shaan Mathur*.

Assume you have a struct defined as below:

struct Tree {
    int data;
    std::vector<Tree*> children;
};

Write a function int countLeaves(Tree* head) that counts the number of leaves in a tree.
HINT: Recursion and Trees tend to go very well together.

#### Example

		      Head
	    N1			 N2
    N3	N4	N5	   N6	N7

This tree has FIVE leaves.

		[nullptr]
		
This "tree" has no leaves.
		

#### Solution

```cpp
#include <vector>

struct Tree {
    int data;
    std::vector<Tree*> children;
};

int countLeaves(Tree* head) {
    /* BASE CASES */

    // head is an empty tree, in case there are no leaves. Thus return 0.
    if (head == nullptr)
        return 0;
    // The node has no children, which is by definition a leaf. Thus return 1.
    if (head->children.size() == 0)
        return 1;

    /* RECURSION */

    // The node has children, so let's count them and return the total count.
    int count = 0;
    for (int i = 0; i < head->children.size(); i++) {
        count += countLeaves(head->children[i]);
    }

    return count;
}
```

---
### generateParenthesis

*Contributed by Gabriel Zhou*.

Given n pairs of parentheses, write a function to generate all combinations of well-formed parentheses.

#### Example

 For example, given n = 3, a solution set is:
 [
 "((()))",
 "(()())",
 "(())()",
 "()(())",
 "()()()"
 ]

#### Solution

```cpp

vector<string> generateParenthesis(int n) {
    vector<string> res;
    addingpar(res, "", n, 0);
    return res;
}
void addingpar(const vector<string>& v, string str, int n, int m) {
    if (n == 0 && m == 0) {
        v.push_back(str);
        return;
    }
    if (m > 0) { addingpar(v, str+")", n, m-1); }
    if (n > 0) { addingpar(v, str+"(", n-1, m+1); }
}
```

---
