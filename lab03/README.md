#lab03

This lab was about checking recursive algorithms by counting how many times each function is called instead of timing it. One result that matched the lecture was binary search, where the call count grew by only 10 when n grew 1,024 times, which fits Θ(log n). One result that surprised me was naive Fibonacci, where going from n = 25 to n = 30 made the calls grow about 11 times (from 242,785 to 2,692,537). Another surprise was that the short `total(A)` function is really Θ(n²) because `A[1:]` copies the list on every call.
