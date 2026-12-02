# Chapter 30: Threads: Thread Synchronisation

## Exercise 30-1

Run:

```bash
make test_1
```

Sample output is:

```text
cc -std=c17 -Wall -Wextra -Wpedantic -Wimplicit-fallthrough -O2 -pthread -D_REENTRANT -D_GNU_SOURCE -I../03_System_Programming_Concepts thread_incr.c -L../Shared_Libraries -ltlpi_base -o thread_incr 
./Ex_1.sh
Num of duplicate values found=595548
```

## Exercise 30-2

Run:

```bash
make test_2
```

Sample output includes:

```text
Test Case #1 (Argument Validation) started.
Test Case #1 (Argument Validation) completed successfully.
Test Case #2 (Searching Empty Trees) started.
Test Case #2 (Searching Empty Trees) completed successfully.
Test Case #3 (Deleting Empty Trees) started.
Test Case #3 (Deleting Empty Trees) completed successfully.
Test Case #4 (Manipulating Balanced Tree) started.
Test case #4-1: (Build balanced Tree) started.
Test case #4-1: (Build balanced Tree) completed successfully.
Test case #4-2: (Search tree) started.
Test case #4-2: (Search tree) completed successfully.
Test case #4-3: (Search for non-existent key) started.
Test case #4-3: (Search for non-existent key) completed successfully.
Test case #4-4: (Insert duplicate key) started.
Test case #4-4: (Insert duplicate key) completed successfully.
Test case #4-5: (Delete then insert an existing key) started.
Test case #4-5: (Delete then insert an existing key) completed successfully.
Test case #4-6: (Delete all keys) started.
Test case #4-6: (Delete all keys) completed successfully.
Test Case #4 (Manipulating Balanced Tree) completed successfully.
Test Case #5 (Manipulating Left-Skewed Binary Tree) started.
Test case #5-1: (Build left-skewed Tree) started.
Test case #5-1: (Build left-skewed Tree) completed successfully.
Test case #5-2: (Search tree) started.
Test case #5-2: (Search tree) completed successfully.
Test case #5-3: (Search for non-existent key) started.
Test case #5-3: (Search for non-existent key) completed successfully.
Test case #5-4: (Insert duplicate key) started.
Test case #5-4: (Insert duplicate key) completed successfully.
Test case #5-5: (Delete then insert an existing key) started.
Test case #5-5: (Delete then insert an existing key) completed successfully.
Test case #5-6: (Delete all keys) started.
Test case #5-6: (Delete all keys) completed successfully.
Test Case #5 (Manipulating Left-Skewed Binary Tree) completed successfully.
Test Case #6 (Manipulating Right-Skewed Binary Tree) started.
Test case #6-1: (Build right-skewed Tree) started.
Test case #6-1: (Build right-skewed Tree) completed successfully.
Test case #6-2: (Search tree) started.
Test case #6-2: (Search tree) completed successfully.
Test case #6-3: (Search for non-existent key) started.
Test case #6-3: (Search for non-existent key) completed successfully.
Test case #6-4: (Insert duplicate key) started.
Test case #6-4: (Insert duplicate key) completed successfully.
Test case #6-5: (Delete then insert an existing key) started.
Test case #6-5: (Delete then insert an existing key) completed successfully.
Test case #6-6: (Delete all keys) started.
Test case #6-6: (Delete all keys) completed successfully.
Test Case #6 (Manipulating Left-Skewed Binary Tree) completed successfully.
```

__NOTE:__ `./Ex_2_v.sh` is used:
1. Compile library code with extra debugging output
1. Optional single-threaded test drivers to debug logic
1. Run test drivers in verbose mode
