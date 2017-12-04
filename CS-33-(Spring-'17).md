### Find out if an int is a Power of Two

*Dawei Huang*.

Without using for loops, find out if an integer is a power of two

#### Example

Input:
256
Output:
True

Input:
0
Output:
False

Input:
1
Output:
True

#### Solution
The first condition is simple: all values of 2^x
are positive.

The second condition relies on a special property of
any integers of the power of two.
In binary forms, all of these integers are
0b00...1...00, 0b1000..., 0b000...1.
This means that when subtracted by one, these integers would
look something like 0b00...111...1.
This makes it easy for n & n-1 to end up as false. Then
all we need to do is to NOT that condition to turn it into true
and return the boolean.

```cpp

bool isAPowerOfTwo(int n) {
    return (n > 0) & !(n & (n-1));
}
```

---

### Logical Operator Assembly Equivalents

*Contributed by Jeffrey Qiu*.


Eggert loves to give wacky problems during exams. So, the following are problems that involve
translating logical operators in C to their assembly equivalents.

Inspired by Eggert's Fall '16 Final Exam


Match the corresponding lines in C to their assembly equivalents.


C:
```cpp
int main(void)
{
        int a = 1;                      // 1
        int b = 0;                      // 2

        if ((!!a) | !b)                 // 3
                return ~a;              // 4

        if ((!!a) & ~b)                 // 5
                return (a && (!!b));    // 6

        if ((a | b) && ((!a) & b))      // 7
                return ((!b) & ~a);     // 8
}                                       // 9```

Assembly:

a. movl   $0x1,-0x4(%rbp)

b. movl   $0x0,-0x8(%rbp)

c.
  4004d8:       83 7d fc 00             cmpl   $0x0,-0x4(%rbp)
  4004dc:       0f 95 c2                setne  %dl
  4004df:       83 7d f8 00             cmpl   $0x0,-0x8(%rbp)
  4004e3:       0f 94 c0                sete   %al
  4004e6:       09 d0                   or     %edx,%eax
  4004e8:       84 c0                   test   %al,%al
  4004ea:       74 07                   je     4004f3 <main+0x2d>

d.
  4004ec:       8b 45 fc                mov    -0x4(%rbp),%eax
  4004ef:       f7 d0                   not    %eax
  4004f1:       eb 62                   jmp    400555 <main+0x8f>

e.
  4004f3:       83 7d fc 00             cmpl   $0x0,-0x4(%rbp)
  4004f7:       0f 95 c0                setne  %al
  4004fa:       0f b6 c0                movzbl %al,%eax
  4004fd:       8b 55 f8                mov    -0x8(%rbp),%edx
  400500:       f7 d2                   not    %edx
  400502:       21 d0                   and    %edx,%eax
  400504:       85 c0                   test   %eax,%eax
  400506:       74 1a                   je     400522 <main+0x5c>

f.
  400508:       83 7d fc 00             cmpl   $0x0,-0x4(%rbp)
  40050c:       74 0d                   je     40051b <main+0x55>
  40050e:       83 7d f8 00             cmpl   $0x0,-0x8(%rbp)
  400512:       74 07                   je     40051b <main+0x55>
  400514:       b8 01 00 00 00          mov    $0x1,%eax
  400519:       eb 3a                   jmp    400555 <main+0x8f>
  40051b:       b8 00 00 00 00          mov    $0x0,%eax
  400520:       eb 33                   jmp    400555 <main+0x8f>

g.
  400522:       8b 45 fc                mov    -0x4(%rbp),%eax
  400525:       0b 45 f8                or     -0x8(%rbp),%eax
  400528:       85 c0                   test   %eax,%eax
  40052a:       74 24                   je     400550 <main+0x8a>
  40052c:       83 7d fc 00             cmpl   $0x0,-0x4(%rbp)
  400530:       0f 94 c0                sete   %al
  400533:       0f b6 c0                movzbl %al,%eax
  400536:       23 45 f8                and    -0x8(%rbp),%eax
  400539:       85 c0                   test   %eax,%eax
  40053b:       74 13                   je     400550 <main+0x8a>

h.
  40053d:       83 7d f8 00             cmpl   $0x0,-0x8(%rbp)
  400541:       0f 94 c0                sete   %al
  400544:       0f b6 c0                movzbl %al,%eax
  400547:       8b 55 fc                mov    -0x4(%rbp),%edx
  40054a:       f7 d2                   not    %edx
  40054c:       21 d0                   and    %edx,%eax
  40054e:       eb 05                   jmp    400555 <main+0x8f>
  400550:       b8 00 00 00 00          mov    $0x0,%eax

i.
  400555:       5d                      pop    %rbp
  400556:       c3                      retq
  400557:       66 0f 1f 84 00 00 00    nopw   0x0(%rax,%rax,1)
  40055e:       00 00
```

#### Solutions
1. a
2. b
3. c
4. d
5. e
6. f
7. g
8. h
9. i

---

### What does a TLB do?

*Contributed by Artiom Arutiunov*.

How does is the function of a translation lookaside buffer (TLB) like that of a cache? How would memory access differ if a system does not have a TLB?

#### Solution

Answer to part 1: The function of a TLB is similar to that of a cache in that it speeds up memory access when the Memory Management Unit (MMU) tries to access a Page Table Entry Address (PTE) from the page table, the TLB is consulted to see whether it contains the sought-after PTE. This way, there is no need to access RAM every time the MMU searches for PTE, as TLB behaves like a cache in expediting the process of memory access and decreasing the amount of times that RAM needs to be directly accessed. Only when the PTE is not found in the TLB is other memory storage consulted, such as other caches and the RAM.

Answer to part 2: Memory access would differ in a system that does not have a TLB by significantly increasing the amount of time it would take to access memory. This is because accessing the RAM to retrieve the corresponding Page Table Entry (PTE) to the Page Table Entry Address (PTEA) means the RAM will spit out the respective PTE, and then the MMU has to access the RAM again – this time with the actual physical address of something in memory to return a piece of data to the CPU. This back-and-forth process significantly slows down CPU performance. 

---

### Race Conditions with Posix Threads

*Contributed by Cian Costello*.

We want to create a program using pthreads that uses a for-loop to iteratively create 10 threads, each of which will create a single child thread before terminating. The multithreaded function will print the respective thread ID of the thread (if it is a parent) or of the parent thread (if it is a child). Solutions must be free of race conditions and memory leaks. Hint: Mutexes and Semaphores need not be used in this solution as these global variables are used to lock shared variables within the multithreaded function... this is not needed to simply print out the thread ID. 

#### Example

Thus, for the initial threads, we should have a total of 20 print statements, 10 for the parent threads and 10 for the child threads. Sample output is as follows:
Thread ID: 0
Thread ID: 1
Thread ID: 2
Thread ID: 3
Thread ID: 4
Thread ID: 5
Thread ID: 6
Thread ID: 8
Thread ID: 7
Thread ID: 9
Thread ID: 0
Thread ID: 1
Thread ID: 2
Thread ID: 3
Thread ID: 4
Thread ID: 5
Thread ID: 6
Thread ID: 7
Thread ID: 8
Thread ID: 9

#### Solution

Although this may seem like a straightforward problem, it is very easy to:
1) Create a race condition between the next increment of the variable "i" in the for-loop that creates the threads and the dereference and assignment of the argument in the multithreaded function to my_ID. 
2) Create a memory leak by forgetting to free the block of memory within the multithreaded function. 

```
#include <stdio.h>
#include <pthread.h>
#include <stdlib.h>

struct thrd_args { //struct to hold thread_ID of the parent and child flag (1 if child thread, 0 if parent thread)
    int thread_ID;
    int child;
};

void* work(void* vargp)
{
    // Assign struct pointer to local arguments and free memory.
    struct thrd_args* args = vargp; 
    int my_ID = args->thread_ID; 
    int my_child = args->child;
    free(args);

    // If thread is parent, create child.
    if (my_child == 0) {
        struct thrd_args *child_args = malloc(sizeof(struct thrd_args));
        pthread_t child_thread;
        child_args->thread_ID = my_ID;
        child_args->child = 1;
        pthread_create(&child_thread, NULL, work, child_args);
        pthread_join(child_thread, NULL);
    }
    printf("Thread ID: %d\n", my_ID);
    return NULL;
}

int main()
{
    pthread_t t_id[10];

    // Create 10 parent threads.
    for (int i = 0; i < 10; i++) {
        struct thrd_args *args = malloc(sizeof(struct thrd_args));
        args->thread_ID = i;
        args->child = 0;
        pthread_create(&t_id[i], NULL, work, args);
    }

    // Wait for all 10 parent threads to terminate.
    for (int i = 0; i < 10; i++) {
        pthread_join(t_id[i], NULL);
    }
}
```
### Type Conversion

*Contributed by Vince Wu*.

Write a function u2f in C that takes in an unsigned and returns a float that has the same bit representation as the unsigned. Hint: use a union.


#### Solution

Unions can be used to read the same bit pattern as different types. 

```
float u2f(unsigned u) 
{
  union {
    unsigned x;
    float y;
  } convert;
  convert.x = u;
  return convert.y;
}
```

---

### Position Independent Code

*Contributed by Andrew Chen*.

Describe the features of position indpedent code (PIC). How and when is it used in the compilation and linkage process?

#### Solution

Position independent code is code that has been compiled such that it can be loaded without needing any relocation. It can be loaded anywhere in memory without having to be modified by the linker. This is used in shared libraries and allows code to be easily shared between processes. To generate references to global variables, compilers use the fact that no matter where an object is loaded into memory, data will always be the same distance from a code segment. PIC references are included in a global offset table (GOT). Additionally, PIC function calls are handled using a GOT along with a procedure linkage table (PLT) at runtime. Each function has its own PLT, and addresses are only resolved once the function has been called for the first time.

---

### Conditional Jumps vs Conditional Moves

*Contributed by Douglas Wong*.

Explain the difference between using conditional jumps and conditional moves in implementing conditional operations. Which one is better in the first example? What about the second example?

Example 1:

`f() {
    --Do some computation --
    if (x>y) {
        --Do some stuff and return--
    } else {
        --Do some other stuff and return--
    }
}`

Example 2:

`f() {
    --Do some computation --
    for (int i = 0; i < length; i++){
        --Do some stuff--
    }
    return;
}`

#### Solution

Conditional moves move some data to or from a register based on the condition codes. Conditional jumps change the instruction pointer depending on if a certain condition code is set. Conditional moves are good since they require fewer steps if one is doing an operation like operating one set of data if a certain condition holds, and otherwise operating on a different set of data. However, because it is possible to branch predict conditional jumps and not really conditional moves, there is a parallelism bonus to using conditional jumps, making them especially good for loops since one tends to repeat the body of the loop and therefore predict correctly.

Example 1 would probably use conditional move and example 2 would probably use conditional jump

---

### Memory position in C/C++ union and IEEE floating point representation 

*Contributed by Hiu Man Yeung*. 

Consider the code below. What will the program print out? 

```cpp 

union U { 
	int i; 
	float f; 
}; 

int main() { 
	U u; 
	u.i = 0x7fc00000; 
	cout << u.f << endl; 
} 
``` 

#### Solution

In C/C++ union, variables share the same memory position. 0x7fc00000 is 0111 1111 1100 0000 0000 0000 0000 0000 in binary, which is nan in IEEE floating point representation. 


---

### Match C Equations With Assembly Code

*Contributed by Ernest Cheng*.

Your problem description. Remember to wrap in-line code in `ticks`!

#### Solution

g, b, e, a, d, f, c

```
__ x=(x<0)?-1:0                    (a) xorq %rdi %rdi
__ x=x*3+5                         (b) leaq 5(%rdi, %rdi, 2)
__ x=x*32                          (c) imulq %rdi %rdx
__ x=0                             (d) movq $1 %rax
__ x=1                             (e) shlq $5 %rdi
__ x=x*5+3                         (f) leaq 3(%rdi, %rdi, 4)
__ x=x*y                           (g) shrq $31 %rdi

```
