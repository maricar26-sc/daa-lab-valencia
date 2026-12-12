4.2 
Explain the bug. Which test failed, and why?
- max_val starts at 0, which assumes every number is at least 0. Tests 2 and 6 failed. In test 2, every item is below 0, so x > max_val is never true and the function returns 0, a value not in the list. In test 6, the empty list has no maximum, but the function silently returns 0.

5.4 Questions
1. When n becomes 10 times bigger, what happens to the linear search count? What about binary search?
- When n becomes 10 times bigger, the linear search count also becomes about 10 times bigger. The binary search count only goes up by about 3 checks (since log₂10 ≈ 3.3).
  
2. In the lecture, we said binary search needs about 20 checks for 1,000,000 names. Does your table agree?
- Yes. The table shows 20 checks for 1,000,000 items, which matches log₂(1,000,000) ≈ 20.
  
3. Binary search is much faster. Why can't we always use it?
- Binary search only works on a sorted list. Sorting costs more than one linear search, so for a single search on unsorted data, linear is cheaper. Binary search also needs direct access to the middle item (like a Python list), so it doesn't suit data structures such as linked lists. For very small lists, the speed difference doesn't matter.

6.1 Questions
1. Run it 3 times. Are the times exactly the same each run? Why or why not?
- No, the times are not exactly the same each run. The computer is also running other processes, the CPU speed and cache state change, and Python's memory handling varies slightly, so each run takes a slightly different time.

2. Compare your times with a classmate's. Are they the same? What does this tell you about using a stopwatch to compare algorithms?
- A classmate's times will differ because of different hardware, Python versions, and background programs. Stopwatch timing depends on the machine and its current load, so it can't fairly compare algorithms. Counting steps gives the same answer on every computer.

Reflection
1. Which part of today's lab was the hardest? What did you do when you got stuck?
- The hardest part was Part 5, especially tracing binary search by hand, because it was easy to lose track of low, high, and mid. When I got stuck, I wrote out the values after each loop step and checked them against the code output.

3. In your own words, why do we count steps instead of only timing our programs?
- I count steps because running time changes with the computer, its load, and the Python version, but the number of steps stays the same everywhere. Step counts show how an algorithm grows as n gets bigger, so we can compare algorithms fairly
