# LeetCode Solutions

This repository contains my solutions to various LeetCode problems implemented in Java. Each solution includes the problem description, approach explanation, and optimized code.

## 📋 Table of Contents

- [Two Sum](#1-two-sum)
- [Linked List Cycle](#141-linked-list-cycle)
- [Running Sum of 1d Array](#1480-running-sum-of-1d-array)
- [Richest Customer Wealth](#1672-richest-customer-wealth)

---

## 1. Two Sum
**Difficulty:** Easy  
**Problem:** [LeetCode #1](https://leetcode.com/problems/two-sum/)

Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`.

**Approach:** 
- Use a HashMap to store numbers and their indices
- For each number, check if the complement (target - current number) exists in the map
- Time Complexity: O(n), Space Complexity: O(n)

**Example:**
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
```

---

## 141. Linked List Cycle
**Difficulty:** Easy  
**Problem:** [LeetCode #141](https://leetcode.com/problems/linked-list-cycle/)

Given head, the head of a linked list, determine if the linked list has a cycle in it.

**Approach:**
- Floyd's Cycle Detection Algorithm (Tortoise and Hare)
- Use two pointers moving at different speeds
- If there's a cycle, the fast pointer will eventually meet the slow pointer
- Time Complexity: O(n), Space Complexity: O(1)

**Example:**
```
Input: head = [3,2,0,-4], pos = 1
Output: true
```

---

## 1480. Running Sum of 1d Array
**Difficulty:** Easy  
**Problem:** [LeetCode #1480](https://leetcode.com/problems/running-sum-of-1d-array/)

Given an array `nums`, return the running sum of the array as `runningSum[i] = sum(nums[0]…nums[i])`.

**Approach:**
- Iterate through the array and maintain a running total
- Store the cumulative sum at each position
- Time Complexity: O(n), Space Complexity: O(1) excluding output array

**Example:**
```
Input: nums = [1,2,3,4]
Output: [1,3,6,10]
```

---

## 1672. Richest Customer Wealth
**Difficulty:** Easy  
**Problem:** [LeetCode #1672](https://leetcode.com/problems/richest-customer-wealth/)

You are given an m x n integer grid `accounts` where `accounts[i][j]` is the amount of money the i-th customer has in the j-th bank. Return the wealth that the richest customer has.

**Approach:**
- For each customer, calculate the sum of all their bank accounts
- Keep track of the maximum wealth found
- Time Complexity: O(m×n), Space Complexity: O(1)

**Example:**
```
Input: accounts = [[1,2,3],[3,2,1]]
Output: 6
```

---

## 🚀 Getting Started

1. Clone this repository
2. Navigate to the specific problem folder
3. Compile and run the Java solution

```bash
javac Solution.java
java Solution
```

## 📝 Notes

- All solutions are implemented in Java
- Each solution includes detailed comments explaining the approach
- Solutions are optimized for time and space complexity
- Problem descriptions and examples are included in each file

## 📊 Progress

- ✅ Two Sum
- ⏳ Linked List Cycle (Incomplete)
- ✅ Running Sum of 1d Array
- ⏳ Richest Customer Wealth (Incomplete)

---

*This repository is continuously updated with new LeetCode solutions.*
