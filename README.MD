<div align="center">

#  Master Dynamic Programming

### *Your Complete Guide to Conquering DP in Data Structures & Algorithms*

[![GitHub Stars](https://img.shields.io/github/stars/suchetrana/master-dp?style=social)](https://github.com/suchetrana/master-dp)
[![Made With Love](https://img.shields.io/badge/Made%20With-Love-red.svg)](https://github.com/suchetrana)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/suchetrana/master-dp/pulls)

*From Zero to Hero in Dynamic Programming* 

[ Resources](#-resources)  [ Roadmap](#-learning-roadmap)  [ Practice](#-practice-platforms)  [ How to Think](#-how-to-think-in-dp)

---

>  **Philosophy:** You don''t need to solve 1000 problems. You need to understand **6 patterns** and practice **strategically**.

</div>

---

##  Table of Contents

- [About This Repository](#-about-this-repository)
- [What is Dynamic Programming?](#-what-is-dynamic-programming)
- [ How to Think in DP](#-how-to-think-in-dp)  NEW
- [ Best Practices](#-best-practices)  NEW
- [ Tips & Tricks](#-tips--tricks)  NEW
- [Prerequisites](#-prerequisites)
- [Learning Roadmap](#-learning-roadmap)
- [The 6 Essential DP Patterns](#-the-6-essential-dp-patterns)
- [Top GitHub Repositories](#-top-github-repositories)
- [YouTube Channels](#-youtube-channels)
- [Practice Platforms](#-practice-platforms)
- [Paid Courses](#-paid-courses-worth-the-investment)
- [Books](#-books)
- [Interview Preparation](#-interview-preparation-checklist)
- [DP Problem Sheet](#-dp-problem-sheet)
- [Common Mistakes to Avoid](#-common-mistakes-to-avoid)
- [Advanced Topics](#-advanced-topics)
- [Contributing](#-contributing)

---

##  About This Repository

Welcome to **Master DP** � a meticulously curated collection of the **best resources, strategies, and practice problems** to help you master Dynamic Programming for coding interviews and competitive programming.

This repository contains:
-  **Comprehensive learning paths** from beginner to advanced
-  **Pattern-based approach** to solve ANY DP problem
-  **400+ curated problems** organized by difficulty
-  **Best free & paid resources** handpicked from across the internet
-  **Interview strategies** used at FAANG companies
-  **Visual explanations** and intuition building
-  **Mental frameworks** for thinking through DP problems

---

##  What is Dynamic Programming?

Dynamic Programming is an **algorithmic paradigm** that solves complex problems by:

1. **Breaking them down** into simpler subproblems
2. **Storing solutions** to subproblems to avoid recomputation (memoization)
3. **Building up solutions** to larger problems (tabulation)

### The DP Mantra

```
DP = Recursion + Memoization (or Tabulation)
```

### When to Use DP?

 Problem has **overlapping subproblems**  
 Problem has **optimal substructure**  
 You''re asked for "maximum", "minimum", "count ways", "longest", etc.

### DP vs Greedy vs Divide & Conquer

| Approach | When to Use | Example |
|----------|-------------|---------|
| **DP** | Optimal substructure + overlapping subproblems | Fibonacci, Knapsack |
| **Greedy** | Locally optimal = globally optimal | Activity Selection |
| **Divide & Conquer** | Independent subproblems | Merge Sort, Binary Search |

---

##  How to Think in DP

> *"The hardest part of DP is not coding�it''s THINKING."*

###  The 5-Step DP Thinking Framework

Use this **systematic approach** every time you encounter a potential DP problem:

```

                    THE DP THINKING FRAMEWORK                     

                                                                   
  STEP 1: RECOGNIZE                                             
   Is there a choice at each step?                              
   Are we optimizing or counting?                               
   Do solutions to subproblems help solve the bigger problem?  
                                                                   
  STEP 2: DEFINE STATE                                          
   What variables uniquely describe where we are?              
   What''s the minimum info needed to make the next decision?   
   dp[i] = ? or dp[i][j] = ?                                    
                                                                   
  STEP 3: FIND RECURRENCE                                       
   How does the current state relate to previous states?       
   What choices do we have at each state?                       
   Write it as: dp[i] = f(dp[smaller states])                  
                                                                   
  STEP 4: IDENTIFY BASE CASES                                   
   What are the smallest subproblems?                           
   What''s trivially true?                                       
   dp[0] = ?, dp[1] = ?                                         
                                                                   
  STEP 5: IMPLEMENT & OPTIMIZE                                  
   Top-down (recursion + memo) or Bottom-up (tabulation)?      
   Can we reduce space complexity?                              
   Test with examples & edge cases                              
                                                                   

```

###  How to RECOGNIZE a DP Problem

Ask yourself these questions:

| Question | If YES  Likely DP |
|----------|-------------------|
| Does the problem ask for **maximum/minimum**? |  Strong signal |
| Does it ask to **count the number of ways**? |  Strong signal |
| Does it ask for **longest/shortest** sequence? |  Strong signal |
| Do I need to make **choices** at each step? |  Strong signal |
| Would brute force be **exponential**? |  Strong signal |
| Can I break this into **similar smaller problems**? |  Strong signal |

#### Keywords That Scream "DP!"

```
"Maximum" | "Minimum" | "Optimal" | "Count ways" | "Longest" | 
"Shortest" | "Possible or not" | "Number of" | "Can we reach" |
"Partition into" | "Subset" | "Subsequence"
```

###  How to DEFINE the State

The state is **the minimum information needed to describe where you are** in the problem.

#### State Definition Template

```
Ask yourself:
 What position/index am I at?
 What resources have I used/remaining?
 What constraints have I satisfied?
 What''s my goal from this position?
```

#### Examples of State Definitions

| Problem | State | Meaning |
|---------|-------|---------|
| **Knapsack** | `dp[i][w]` | Max value using items 0..i with capacity w |
| **LCS** | `dp[i][j]` | LCS length of first i chars of s1, first j chars of s2 |
| **Climbing Stairs** | `dp[i]` | Number of ways to reach step i |
| **Stock Buy/Sell** | `dp[i][hold]` | Max profit on day i, holding (1) or not (0) |
| **Edit Distance** | `dp[i][j]` | Min edits to convert s1[0..i] to s2[0..j] |

###  How to FIND the Recurrence Relation

> *"The recurrence is just asking: What choices do I have, and what happens after each choice?"*

#### The Universal Template

```python
dp[current_state] = best_of(
    choice_1 + dp[resulting_state_1],
    choice_2 + dp[resulting_state_2],
    ...
)
```

#### Thinking Process for Recurrence

```
1. Stand at state i
2. List ALL possible choices at state i
3. For each choice:
   - What immediate cost/benefit do I get?
   - What new state do I land in?
4. Combine using max/min/sum based on problem type
```

###  Visualization: The DP Table Mental Model

Think of DP as **filling in a table** where:
- Each cell represents a **state**
- Cell value is the **answer for that state**
- Each cell is computed from **previously computed cells**

```
Example: LCS of "ABCD" and "AEBD"

      ""  A   E   B   D
  "" [ 0   0   0   0   0 ]
  A  [ 0   1   1   1   1 ]   Each cell depends on
  B  [ 0   1   1   2   2 ]    cells above, left, or
  C  [ 0   1   1   2   2 ]    diagonal
  D  [ 0   1   1   2   3 ]
```

###  Pattern Matching: Which DP Pattern Am I Looking At?

```

              PATTERN IDENTIFICATION FLOWCHART                

                                                               
  Q: Include/Exclude items with capacity constraint?          
   YES   KNAPSACK PATTERN                                
                                                               
  Q: Comparing two sequences for common elements?             
   YES   LCS PATTERN                                     
                                                               
  Q: Finding longest increasing/decreasing sequence?          
   YES   LIS PATTERN                                     
                                                               
  Q: Partitioning array/string optimally?                     
   YES   MCM/PARTITION PATTERN                           
                                                               
  Q: Moving through a grid/matrix?                            
   YES   GRID DP PATTERN                                 
                                                               
  Q: States with specific conditions (hold/sold/cooldown)?    
   YES   STATE MACHINE DP                                
                                                               

```

###  Worked Example: Thinking Through a Problem

**Problem:** Given coins [1, 2, 5], find minimum coins to make amount 11.

```
STEP 1: RECOGNIZE
 Asks for "minimum"   Optimization
 Can use coins multiple times  Unbounded choices
 Smaller amounts help solve larger amounts   Optimal substructure
 VERDICT: This is a DP problem! (Unbounded Knapsack variant)

STEP 2: DEFINE STATE
 What do I need to track?  Current amount to make
 dp[amount] = minimum coins to make this amount
 Goal: Find dp[11]

STEP 3: FIND RECURRENCE
 At amount i, I can use any coin c where c  i
 If I use coin c, I need dp[i - c] more coins
 Try all coins, take minimum:
 dp[i] = min(dp[i - c] + 1) for all valid coins c

STEP 4: BASE CASES
 dp[0] = 0 (need 0 coins to make amount 0)
 dp[negative] = infinity (impossible)

STEP 5: IMPLEMENT
 Use bottom-up tabulation
 Fill dp[1] to dp[11] in order
 Return dp[11]

TRACE:
dp = [0, 1, 1, 2, 2, 1, 2, 2, 3, 3, 2, 3]
                            
     0  1  2        5          10  11

Answer: dp[11] = 3 (coins: 5 + 5 + 1)
```

---

##  Best Practices

###  Before You Code

| Practice | Why It Matters |
|----------|----------------|
| **Draw examples by hand** | Helps you see the pattern before coding |
| **Identify the recurrence first** | The code is just translation of the recurrence |
| **Start with recursion** | It''s easier to think recursively, then optimize |
| **Write base cases explicitly** | 80% of DP bugs are in base cases |
| **Verify with small inputs** | dp[0], dp[1], dp[2] should make sense |

###  While You Code

```python
#  GOOD: Clear state definition
def solve(n):
    # dp[i] = number of ways to reach step i
    dp = [0] * (n + 1)
    dp[0] = 1  # Base case: 1 way to stay at ground
    ...

#  BAD: No comments, unclear meaning
def solve(n):
    dp = [0] * (n + 1)
    dp[0] = 1
    ...
```

###  State Definition Best Practices

1. **Use meaningful variable names**
   ```python
   #  Good
   dp_ways[step] = count
   
   #  Bad
   d[i] = x
   ```

2. **Document what each dimension means**
   ```python
   # dp[i][j][k] where:
   # i = current position
   # j = remaining capacity
   # k = 0 (not holding) or 1 (holding)
   ```

3. **Choose the right data structure**
   - 1D array for single dimension states
   - 2D array for two dimensions
   - HashMap for sparse states or complex keys

###  Recurrence Best Practices

1. **Handle edge cases in recurrence, not separately**
   ```python
   #  Good: Built into recurrence
   dp[i] = dp[i-1] + (dp[i-2] if i >= 2 else 0)
   
   #  Okay but verbose: Separate handling
   if i >= 2:
       dp[i] = dp[i-1] + dp[i-2]
   else:
       dp[i] = dp[i-1]
   ```

2. **Check array bounds**
   ```python
   # Always ensure i-1, i-2, etc. are valid indices
   for i in range(2, n + 1):  # Start from 2 since we access i-2
   ```

###  After You Code

| Practice | How |
|----------|-----|
| **Trace through your solution** | Pick input, manually fill DP table |
| **Test edge cases** | Empty input, single element, all same values |
| **Check for overflow** | Use modulo if required (10^9 + 7) |
| **Optimize if needed** | Space reduction is often possible |

---

##  Tips & Tricks

###  Speed Up Your Solving

#### Trick 1: The "Recursion First" Strategy
```
1. Write pure recursive solution (ignore efficiency)
2. Add memoization (just add cache)
3. Convert to tabulation if needed
4. Optimize space if possible
```

#### Trick 2: Identify Subproblem by Working Backwards
```
Instead of: "How do I build up to the solution?"
Think:      "If I knew the answer to smaller inputs, how would I use it?"
```

#### Trick 3: The "Last Element" Technique
```
For sequences (arrays/strings):
- Focus on the LAST element
- Ask: "What if I include it? What if I exclude it?"
- This naturally gives you the recurrence
```

###  Quick Pattern Recognition Tips

| See This | Think This |
|----------|------------|
| "Subset", "Partition" | 0/1 Knapsack |
| "Unlimited supply" | Unbounded Knapsack |
| Two strings | LCS/Edit Distance |
| "Strictly increasing" | LIS |
| "Partition optimally" | MCM |
| Grid movement | Grid DP |
| "Consecutive days" | State Machine DP |

###  Optimization Tricks

#### Space Optimization Patterns

```python
# When dp[i] only depends on dp[i-1]:
# Before: O(n) space
dp = [0] * n
for i in range(1, n):
    dp[i] = dp[i-1] + something

# After: O(1) space  
prev = 0
for i in range(1, n):
    curr = prev + something
    prev = curr
```

```python
# When dp[i] depends on dp[i-1] row in 2D:
# Before: O(n*m) space
dp = [[0] * m for _ in range(n)]

# After: O(m) space - use two rows
prev_row = [0] * m
curr_row = [0] * m
```

#### Memoization Shortcuts (Python)

```python
from functools import lru_cache

@lru_cache(maxsize=None)  # Automatic memoization!
def solve(i, j):
    if base_case:
        return base_value
    return recurrence
```

###  Debugging Tips

| Bug | Likely Cause | Fix |
|-----|--------------|-----|
| Wrong answer on small input | Base case error | Print dp[0], dp[1], verify manually |
| Index out of bounds | Loop bounds wrong | Check `range()` start/end |
| Answer is 0 or infinity | Initialization error | Check initial values |
| Random wrong answers | Recurrence error | Print entire DP table, trace |
| TLE (Time Limit Exceeded) | No memoization | Add `@lru_cache` or dictionary |

###  Interview-Specific Tips

1. **Communicate your thought process**
   - "I notice this has overlapping subproblems because..."
   - "The state I need to track is..."
   - "My recurrence would be..."

2. **Start simple, optimize later**
   - Write O(n) space solution first
   - Mention optimization: "We could reduce space to O(1) by..."

3. **Use examples to validate**
   - "Let me trace through with input [1, 2, 3]..."
   - Build the DP table on the whiteboard

4. **Know your patterns cold**
   - "This is a classic LCS variant"
   - "This follows the unbounded knapsack pattern"

###  Complexity Analysis Templates

| Pattern | Time | Space | Optimized Space |
|---------|------|-------|-----------------|
| 1D DP | O(n) | O(n) | O(1) possible |
| 2D DP | O(nm) | O(nm) | O(min(n,m)) possible |
| Knapsack | O(nW) | O(nW) | O(W) possible |
| LCS | O(nm) | O(nm) | O(min(n,m)) |
| LIS | O(n) or O(n log n) | O(n) | O(n) |
| MCM | O(n) | O(n) | O(n) |

---

##  Prerequisites

Before diving into DP, ensure you''re comfortable with:

### Must-Know Topics
-  **Arrays & Strings** � Basic manipulation
-  **Recursion** � The foundation of DP (spend time here!)
-  **Time & Space Complexity** � Big O notation
-  **Hash Maps** � For memoization
-  **Basic Problem Solving** � Solved at least 50 easy problems

### Nice to Have
-  **Backtracking** � Helps with recursive thinking
-  **Graph Traversal** � DFS/BFS patterns similar to DP
-  **Greedy Algorithms** � To contrast with DP

>  **If you struggle with recursion, STOP. Master recursion first.** DP without recursion is like coding without a keyboard.

---

##  Learning Roadmap

###  12-Week Mastery Plan

```

                    THE DP JOURNEY                            


Week 1-2:  Foundation
 Understand recursion deeply
 Learn memoization vs tabulation
 Solve: Fibonacci, Climbing Stairs, Min Cost Climbing Stairs
 Watch: Aditya Verma recursion playlist

Week 3-4:  0/1 Knapsack Family (Core Pattern)
 0/1 Knapsack, Subset Sum, Equal Sum Partition
 Target Sum, Count of Subset Sum
 Minimum Subset Sum Difference
 Solve: 10-12 problems

Week 5-6:  Unbounded Knapsack + LCS
 Rod Cutting, Coin Change (ways & min coins)
 LCS, Longest Common Substring
 Print LCS, Shortest Common Supersequence
 Solve: 10-12 problems

Week 7-8:  LIS + MCM/Partition DP
 LIS (O(n) and O(n log n))
 Russian Doll, Maximum Sum Increasing Subsequence
 Matrix Chain Multiplication, Palindrome Partitioning
 Burst Balloons, Scramble String
 Solve: 10-15 problems

Week 9-10:  DP on Grids, Strings, Trees
 Unique Paths, Min Path Sum, Triangle
 Edit Distance, Distinct Subsequences
 House Robber I/II/III, Binary Tree DP
 Solve: 15-20 problems

Week 11:  Stock Problems + State Machine DP
 Best Time to Buy & Sell Stock (all variants)
 State machine DP concept
 Bitmask DP introduction
 Solve: 8-10 problems

Week 12:  Advanced + Mock Interviews
 Hard problems from each pattern
 CSES DP section completion
 LeetCode contest problems
 Mock interviews with DP focus
 Review and solidify weak areas
```

###  Daily Practice Schedule

| Day | Focus | Time | Problems |
|-----|-------|------|----------|
| **Mon-Wed** | Learn new pattern | 2-3 hrs | 2-3 problems |
| **Thu-Fri** | Reinforce pattern | 2 hrs | 3-4 problems |
| **Saturday** | Mixed review | 2 hrs | 4-5 old problems |
| **Sunday** | Contest / Hard | 3 hrs | 1-2 new + contest |

---

##  The 6 Essential DP Patterns

> Master these 6 patterns and you can solve **95% of DP interview problems**.

### 1 **0/1 Knapsack** 

**Core Idea:** Include or exclude each item (binary choice)

**When to Use:**
- You have items with weights/values
- Each item can be used at most once
- You have a capacity constraint

**Template (Python):**
```python
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]
    
    for i in range(1, n + 1):
        for w in range(1, capacity + 1):
            if weights[i-1] <= w:
                dp[i][w] = max(
                    values[i-1] + dp[i-1][w - weights[i-1]],  # include
                    dp[i-1][w]                                 # exclude
                )
            else:
                dp[i][w] = dp[i-1][w]
    
    return dp[n][capacity]
```

**Template (Java):**
```java
public int knapsack(int[] weights, int[] values, int capacity) {
    int n = weights.length;
    int[][] dp = new int[n + 1][capacity + 1];
    
    for (int i = 1; i <= n; i++) {
        for (int w = 1; w <= capacity; w++) {
            if (weights[i-1] <= w) {
                dp[i][w] = Math.max(
                    values[i-1] + dp[i-1][w - weights[i-1]],  // include
                    dp[i-1][w]                                 // exclude
                );
            } else {
                dp[i][w] = dp[i-1][w];
            }
        }
    }
    return dp[n][capacity];
}
```

**Template (C++):**
```cpp
int knapsack(vector<int>& weights, vector<int>& values, int capacity) {
    int n = weights.size();
    vector<vector<int>> dp(n + 1, vector<int>(capacity + 1, 0));
    
    for (int i = 1; i <= n; i++) {
        for (int w = 1; w <= capacity; w++) {
            if (weights[i-1] <= w) {
                dp[i][w] = max(
                    values[i-1] + dp[i-1][w - weights[i-1]],  // include
                    dp[i-1][w]                                 // exclude
                );
            } else {
                dp[i][w] = dp[i-1][w];
            }
        }
    }
    return dp[n][capacity];
}
```

**Problems:**
- [ ] 0/1 Knapsack (classic)
- [ ] Subset Sum
- [ ] Equal Sum Partition
- [ ] Count of Subset Sum
- [ ] Target Sum (LeetCode 494)
- [ ] Minimum Subset Sum Difference
- [ ] Partition Equal Subset Sum (LeetCode 416)
- [ ] Last Stone Weight II (LeetCode 1049)

---

### 2 **Unbounded Knapsack** 

**Core Idea:** Can use each item unlimited times

**When to Use:**
- Items can be reused
- No limit on how many times each item is picked

**Template (Python):**
```python
def unbounded_knapsack(weights, values, capacity):
    dp = [0] * (capacity + 1)
    
    for w in range(1, capacity + 1):
        for i in range(len(weights)):
            if weights[i] <= w:
                dp[w] = max(dp[w], values[i] + dp[w - weights[i]])
    
    return dp[capacity]
```

**Template (Java):**
```java
public int unboundedKnapsack(int[] weights, int[] values, int capacity) {
    int[] dp = new int[capacity + 1];
    
    for (int w = 1; w <= capacity; w++) {
        for (int i = 0; i < weights.length; i++) {
            if (weights[i] <= w) {
                dp[w] = Math.max(dp[w], values[i] + dp[w - weights[i]]);
            }
        }
    }
    return dp[capacity];
}
```

**Template (C++):**
```cpp
int unboundedKnapsack(vector<int>& weights, vector<int>& values, int capacity) {
    vector<int> dp(capacity + 1, 0);
    
    for (int w = 1; w <= capacity; w++) {
        for (int i = 0; i < weights.size(); i++) {
            if (weights[i] <= w) {
                dp[w] = max(dp[w], values[i] + dp[w - weights[i]]);
            }
        }
    }
    return dp[capacity];
}
```

**Problems:**
- [ ] Rod Cutting
- [ ] Coin Change (LeetCode 322) � minimum coins
- [ ] Coin Change 2 (LeetCode 518) � count ways
- [ ] Maximum Ribbon Cut
- [ ] Minimum Cost For Tickets (LeetCode 983)
- [ ] Integer Break (LeetCode 343)

---

### 3 **Longest Common Subsequence (LCS)** 

**Core Idea:** Find longest sequence common to two strings

**When to Use:**
- Comparing two strings/sequences
- Finding common/different elements

**Template (Python):**
```python
def lcs(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = 1 + dp[i-1][j-1]
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    
    return dp[m][n]
```

**Template (Java):**
```java
public int lcs(String text1, String text2) {
    int m = text1.length(), n = text2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i-1) == text2.charAt(j-1)) {
                dp[i][j] = 1 + dp[i-1][j-1];
            } else {
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }
    return dp[m][n];
}
```

**Template (C++):**
```cpp
int lcs(string text1, string text2) {
    int m = text1.length(), n = text2.length();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1[i-1] == text2[j-1]) {
                dp[i][j] = 1 + dp[i-1][j-1];
            } else {
                dp[i][j] = max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }
    return dp[m][n];
}
```

**Problems:**
- [ ] Longest Common Subsequence (LeetCode 1143)
- [ ] Longest Common Substring
- [ ] Shortest Common Supersequence (LeetCode 1092)
- [ ] Longest Palindromic Subsequence (LeetCode 516)
- [ ] Edit Distance (LeetCode 72)
- [ ] Distinct Subsequences (LeetCode 115)
- [ ] Wildcard Matching (LeetCode 44)

---

### 4 **Longest Increasing Subsequence (LIS)** 

**Core Idea:** Find longest strictly increasing subsequence

**When to Use:**
- Finding increasing/decreasing patterns
- Ordering constraints

**Template O(n²) - Python:**
```python
def lengthOfLIS(nums):
    n = len(nums)
    dp = [1] * n
    
    for i in range(1, n):
        for j in range(i):
            if nums[i] > nums[j]:
                dp[i] = max(dp[i], dp[j] + 1)
    
    return max(dp)
```

**Template O(n²) - Java:**
```java
public int lengthOfLIS(int[] nums) {
    int n = nums.length;
    int[] dp = new int[n];
    Arrays.fill(dp, 1);
    
    int maxLen = 1;
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[i] > nums[j]) {
                dp[i] = Math.max(dp[i], dp[j] + 1);
            }
        }
        maxLen = Math.max(maxLen, dp[i]);
    }
    return maxLen;
}
```

**Template O(n²) - C++:**
```cpp
int lengthOfLIS(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, 1);
    
    int maxLen = 1;
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[i] > nums[j]) {
                dp[i] = max(dp[i], dp[j] + 1);
            }
        }
        maxLen = max(maxLen, dp[i]);
    }
    return maxLen;
}
```

**Template O(n log n) - Python (Binary Search):**
```python
from bisect import bisect_left

def lengthOfLIS(nums):
    tails = []
    
    for num in nums:
        pos = bisect_left(tails, num)
        if pos == len(tails):
            tails.append(num)
        else:
            tails[pos] = num
    
    return len(tails)
```

**Template O(n log n) - Java (Binary Search):**
```java
public int lengthOfLIS(int[] nums) {
    List<Integer> tails = new ArrayList<>();
    
    for (int num : nums) {
        int pos = Collections.binarySearch(tails, num);
        if (pos < 0) pos = -(pos + 1);
        
        if (pos == tails.size()) {
            tails.add(num);
        } else {
            tails.set(pos, num);
        }
    }
    return tails.size();
}
```

**Template O(n log n) - C++ (Binary Search):**
```cpp
int lengthOfLIS(vector<int>& nums) {
    vector<int> tails;
    
    for (int num : nums) {
        auto pos = lower_bound(tails.begin(), tails.end(), num);
        if (pos == tails.end()) {
            tails.push_back(num);
        } else {
            *pos = num;
        }
    }
    return tails.size();
}
```

**Problems:**
- [ ] Longest Increasing Subsequence (LeetCode 300)
- [ ] Russian Doll Envelopes (LeetCode 354)
- [ ] Maximum Length of Pair Chain (LeetCode 646)
- [ ] Number of LIS (LeetCode 673)
- [ ] Longest Bitonic Subsequence

---

### 5 **Matrix Chain Multiplication / Partition DP** 

**Core Idea:** Try all partition points, recurse on both sides

**When to Use:**
- Optimal way to partition/split
- Merging intervals or ranges

**Template (Python - Top-Down):**
```python
def mcm(arr, i, j, memo):
    if i >= j:
        return 0
    
    if (i, j) in memo:
        return memo[(i, j)]
    
    min_cost = float('inf')
    
    for k in range(i, j):
        cost = (mcm(arr, i, k, memo) + 
                mcm(arr, k+1, j, memo) + 
                arr[i-1] * arr[k] * arr[j])
        min_cost = min(min_cost, cost)
    
    memo[(i, j)] = min_cost
    return min_cost
```

**Template (Java - Top-Down):**
```java
private int[][] memo;

public int mcm(int[] arr) {
    int n = arr.length;
    memo = new int[n][n];
    for (int[] row : memo) Arrays.fill(row, -1);
    return solve(arr, 1, n - 1);
}

private int solve(int[] arr, int i, int j) {
    if (i >= j) return 0;
    if (memo[i][j] != -1) return memo[i][j];
    
    int minCost = Integer.MAX_VALUE;
    for (int k = i; k < j; k++) {
        int cost = solve(arr, i, k) + solve(arr, k + 1, j) 
                   + arr[i-1] * arr[k] * arr[j];
        minCost = Math.min(minCost, cost);
    }
    return memo[i][j] = minCost;
}
```

**Template (C++ - Top-Down):**
```cpp
vector<vector<int>> memo;

int mcm(vector<int>& arr) {
    int n = arr.size();
    memo.assign(n, vector<int>(n, -1));
    return solve(arr, 1, n - 1);
}

int solve(vector<int>& arr, int i, int j) {
    if (i >= j) return 0;
    if (memo[i][j] != -1) return memo[i][j];
    
    int minCost = INT_MAX;
    for (int k = i; k < j; k++) {
        int cost = solve(arr, i, k) + solve(arr, k + 1, j)
                   + arr[i-1] * arr[k] * arr[j];
        minCost = min(minCost, cost);
    }
    return memo[i][j] = minCost;
}
```

**Problems:**
- [ ] Matrix Chain Multiplication
- [ ] Palindrome Partitioning II (LeetCode 132)
- [ ] Burst Balloons (LeetCode 312)
- [ ] Scramble String (LeetCode 87)
- [ ] Stone Game series

---

### 6 **DP on Grids / Trees / Strings / Stocks** 

**Core Idea:** State transitions based on problem structure

**Grid DP Template (Python):**
```python
def uniquePaths(m, n):
    dp = [[0] * n for _ in range(m)]
    
    # Initialize first row and column
    for i in range(m):
        dp[i][0] = 1
    for j in range(n):
        dp[0][j] = 1
    
    # Fill the DP table
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i-1][j] + dp[i][j-1]
    
    return dp[m-1][n-1]
```

**Grid DP Template (Java):**
```java
public int uniquePaths(int m, int n) {
    int[][] dp = new int[m][n];
    
    // Initialize first row and column
    for (int i = 0; i < m; i++) dp[i][0] = 1;
    for (int j = 0; j < n; j++) dp[0][j] = 1;
    
    // Fill the DP table
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
        }
    }
    return dp[m-1][n-1];
}
```

**Grid DP Template (C++):**
```cpp
int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, 0));
    
    // Initialize first row and column
    for (int i = 0; i < m; i++) dp[i][0] = 1;
    for (int j = 0; j < n; j++) dp[0][j] = 1;
    
    // Fill the DP table
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
        }
    }
    return dp[m-1][n-1];
}
```

**Problems:**

**Grid DP:**
- [ ] Unique Paths (LeetCode 62)
- [ ] Minimum Path Sum (LeetCode 64)
- [ ] Triangle (LeetCode 120)
- [ ] Maximal Square (LeetCode 221)
- [ ] Dungeon Game (LeetCode 174)

**Stock Problems:**
- [ ] Best Time to Buy & Sell Stock (LeetCode 121)
- [ ] Best Time to Buy & Sell Stock II (LeetCode 122)
- [ ] Best Time to Buy & Sell Stock III (LeetCode 123)
- [ ] Best Time to Buy & Sell Stock with Cooldown (LeetCode 309)

**House Robber:**
- [ ] House Robber (LeetCode 198)
- [ ] House Robber II (LeetCode 213)
- [ ] House Robber III (LeetCode 337) � Tree DP

---

##  Common Mistakes to Avoid

###  Mistake 1: Starting with DP Table Instead of Recursion

**Wrong Approach:**
- Immediately trying to build a 2D table
- Getting confused about what each cell means

**Right Approach:**
- Write recursive solution first
- Add memoization
- Then convert to tabulation if needed

###  Mistake 2: Wrong Base Cases

```python
#  Wrong: Forgot to handle dp[0]
dp = [0] * n
for i in range(1, n):
    dp[i] = dp[i-1] + 1

#  Right: Explicitly set base case
dp = [0] * n
dp[0] = 1  # or whatever the base case should be
for i in range(1, n):
    dp[i] = dp[i-1] + 1
```

###  Mistake 3: Off-by-One Errors

```python
#  Wrong: Index out of bounds
for i in range(n):
    dp[i] = dp[i-1] + dp[i-2]  # What if i=0 or i=1?

#  Right: Start from safe index
dp[0] = 0
dp[1] = 1
for i in range(2, n):
    dp[i] = dp[i-1] + dp[i-2]
```

###  Mistake 4: Not Considering All States

```python
#  Wrong: Missing a state
# In stock problems, forgetting to track if we''re holding or not

#  Right: Track all necessary states
dp[i][0] = max profit on day i when NOT holding stock
dp[i][1] = max profit on day i when holding stock
```

###  Mistake 5: Copying Instead of Computing

```python
#  Wrong: Python reference trap
dp = [[0] * m] * n  # All rows reference same list!

#  Right: Create independent rows
dp = [[0] * m for _ in range(n)]
```

---

##  Top GitHub Repositories

###  Mega Repositories (100K+ )

| Repository | Stars | Best For |
|------------|-------|----------|
| [labuladong/fucking-algorithm](https://github.com/labuladong/fucking-algorithm) | 132K+ |  THE BEST for DP pattern explanations |
| [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python) | 190K+ | Complete DP implementations |
| [trekhleb/javascript-algorithms](https://github.com/trekhleb/javascript-algorithms) | 180K+ | Visual explanations |

###  DP-Focused Repositories

| Repository | Why It''s Great |
|------------|----------------|
| [kdn251/interviews](https://github.com/kdn251/interviews) | Interview-focused |
| [williamfiset/Algorithms](https://github.com/williamfiset/Algorithms) | With YouTube videos |
| [SeanPrashad/leetcode-patterns](https://github.com/SeanPrashad/leetcode-patterns) | Pattern-based |
| [neetcode-gh/leetcode](https://github.com/neetcode-gh/leetcode) | NeetCode solutions |

---

##  YouTube Channels

| Channel | What Makes It Special | Link |
|---------|----------------------|------|
| **Aditya Verma** |  THE DP PLAYLIST � Every pattern covered | [Watch](https://youtube.com/@TheAdityaVerma) |
| **NeetCode** | Structured roadmap: 1D DP  2D DP | [Watch](https://youtube.com/@NeetCode) |
| **take U forward (Striver)** | Complete DP series (56 videos) | [Watch](https://youtube.com/@takeUforward) |
| **Abdul Bari** | Best for understanding concepts | [Watch](https://youtube.com/@abdul_bari) |
| **William Fiset** | Visualizations + GitHub repo | [Watch](https://youtube.com/@WilliamFiset-videos) |
| **Errichto** | Competitive programming DP | [Watch](https://youtube.com/@Errichto) |
| **Reducible** | Beautiful visual explanations | [Watch](https://youtube.com/@Reducible) |

---

##  Practice Platforms

| Platform | What''s Great | Link |
|----------|--------------|------|
| **LeetCode** | 400+ DP problems, company tags | [leetcode.com](https://leetcode.com/problemset/?topicSlugs=dynamic-programming) |
| **AtCoder DP Contest** |  26 classic DP problems | [atcoder.jp/contests/dp](https://atcoder.jp/contests/dp) |
| **CSES Problem Set** | ~19 curated DP problems | [cses.fi/problemset](https://cses.fi/problemset/) |
| **Codeforces** | Competitive DP by rating | [codeforces.com](https://codeforces.com/problemset?tags=dp) |

---

##  Paid Courses (Worth the Investment)

| Course | Platform | Why |
|--------|----------|-----|
| **Grokking Dynamic Programming Patterns** | Educative.io |  BEST paid resource |
| **Algorithms Specialization** | Coursera (Stanford) | Academic rigor |
| **LeetCode Premium** | leetcode.com | Company tags, frequency |
| **MIT 6.006 / 6.046** | MIT OCW | FREE world-class lectures |

---

##  Books

| Book | Author | Best For |
|------|--------|----------|
| **Introduction to Algorithms (CLRS)** | Cormen et al. | Theory & foundations |
| **Algorithm Design Manual** | Steven Skiena | Practical problem-solving |
| **Algorithms** | Jeff Erickson | Excellent DP chapter (FREE) |
| **Grokking Algorithms** | Aditya Bhargava | Visual, beginner-friendly |

---

##  Interview Preparation Checklist

### Before the Interview (Weeks 1-11)
- [ ] Completed 12-week roadmap
- [ ] Solved 150+ DP problems across all patterns
- [ ] Can identify DP pattern in < 2 minutes
- [ ] Memorized 6 pattern templates
- [ ] Completed AtCoder DP Contest
- [ ] Solved CSES DP section

### Week Before Interview
- [ ] Review all 6 patterns (1 pattern/day)
- [ ] Solve 2-3 medium problems per day
- [ ] Practice explaining solutions out loud
- [ ] Mock interview with DP focus

### During the Interview

```
1. LISTEN carefully � Identify constraints
2. ASK clarifying questions � Edge cases, input range
3. THINK out loud � Share your thought process
4. START with brute force � Then optimize to DP
5. IDENTIFY the pattern � "This looks like LCS..."
6. WRITE recursive solution � Then add memoization
7. TEST with examples � Include edge cases
8. ANALYZE complexity � Time & space
```

### Common DP Interview Questions by Company

| Company | Focus Problems |
|---------|---------------|
| **Google** | Edit Distance, Word Break II, Burst Balloons |
| **Amazon** | Coin Change, Word Break, House Robber |
| **Meta** | LIS, Partition Equal Subset Sum, Unique Paths |
| **Microsoft** | Climbing Stairs, Maximum Subarray, LCS |
| **Apple** | Buy/Sell Stock series, Decode Ways, Triangle |

---

##  DP Problem Sheet (150 Problems)

###  Beginner (Easy) � Master These First

- [ ] Fibonacci Number (LeetCode 509)
- [ ] Climbing Stairs (LeetCode 70)
- [ ] Min Cost Climbing Stairs (LeetCode 746)
- [ ] House Robber (LeetCode 198)
- [ ] Maximum Subarray (LeetCode 53)
- [ ] Pascal''s Triangle (LeetCode 118)
- [ ] Is Subsequence (LeetCode 392)
- [ ] Counting Bits (LeetCode 338)
- [ ] N-th Tribonacci Number (LeetCode 1137)
- [ ] Range Sum Query (LeetCode 303)

###  Intermediate (Medium)

**Knapsack Family:**
- [ ] Partition Equal Subset Sum (LeetCode 416)
- [ ] Target Sum (LeetCode 494)
- [ ] Coin Change (LeetCode 322)
- [ ] Coin Change 2 (LeetCode 518)
- [ ] Last Stone Weight II (LeetCode 1049)
- [ ] Ones and Zeroes (LeetCode 474)

**LCS Family:**
- [ ] Longest Common Subsequence (LeetCode 1143)
- [ ] Edit Distance (LeetCode 72)
- [ ] Delete Operation for Two Strings (LeetCode 583)
- [ ] Longest Palindromic Subsequence (LeetCode 516)
- [ ] Shortest Common Supersequence (LeetCode 1092)

**LIS Family:**
- [ ] Longest Increasing Subsequence (LeetCode 300)
- [ ] Number of LIS (LeetCode 673)
- [ ] Russian Doll Envelopes (LeetCode 354)
- [ ] Longest Increasing Path in Matrix (LeetCode 329)

**Grid DP:**
- [ ] Unique Paths (LeetCode 62)
- [ ] Minimum Path Sum (LeetCode 64)
- [ ] Triangle (LeetCode 120)
- [ ] Maximal Square (LeetCode 221)

**String DP:**
- [ ] Word Break (LeetCode 139)
- [ ] Decode Ways (LeetCode 91)
- [ ] Palindromic Substrings (LeetCode 647)
- [ ] Longest Palindromic Substring (LeetCode 5)

###  Advanced (Hard)

- [ ] Regular Expression Matching (LeetCode 10)
- [ ] Wildcard Matching (LeetCode 44)
- [ ] Burst Balloons (LeetCode 312)
- [ ] Edit Distance (LeetCode 72)
- [ ] Dungeon Game (LeetCode 174)
- [ ] Cherry Pickup (LeetCode 741)
- [ ] Scramble String (LeetCode 87)
- [ ] Distinct Subsequences (LeetCode 115)
- [ ] Palindrome Partitioning II (LeetCode 132)
- [ ] Word Break II (LeetCode 140)
- [ ] Russian Doll Envelopes (LeetCode 354)
- [ ] Best Time to Buy & Sell Stock IV (LeetCode 188)
- [ ] AtCoder DP Contest � All 26 problems
- [ ] CSES DP section � All 19 problems

---

##  Advanced Topics

### Digit DP
- Count numbers with specific digit properties
- Example: Count Integers With Even Digit Sum

### Bitmask DP
- State representation using bits
- Example: Traveling Salesman Problem

### Tree DP
- DP on tree structures
- Example: House Robber III, Binary Tree Cameras

### State Machine DP
- Modeling states and transitions
- Example: Stock problems with states (hold/sold/cooldown)

### DP with Binary Search Optimization
- Example: LIS in O(n log n)

### Convex Hull Trick (CHT)
- Optimizing DP with linear functions
- Advanced competitive programming topic

---

##  Contributing

Found a great resource? Want to add a problem? Contributions are welcome!

1. Fork this repository
2. Add your resource/problem to the appropriate section
3. Follow the existing format
4. Submit a pull request

---

<div align="center">

###  If this helped you, star the repo!

**Made with  by [suchetrana](https://github.com/suchetrana)**

*Last Updated: February 2026*

---

**Remember:** Consistency beats intensity. 1 hour daily > 7 hours once a week.

*"The only way to learn DP is by solving DP problems."*

**Now go crush those DP problems! **

</div>
