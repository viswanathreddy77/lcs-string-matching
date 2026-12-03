# String Matching with Longest Common Subsequence (LCS)

DAA Implementation Assignment, Topic 63: String Matching Algorithm Web App
(two text inputs, highlighted common sequence output).

**Live demo:** <paste your GitHub Pages / Netlify link here>

## What it does
- Takes two strings (DNA or plain text, up to 500 characters each).
- Builds the LCS dynamic programming table.
- Backtracks to recover the LCS and highlights it in both inputs.
- Shows the table with the backtracking path outlined (strings up to 25 characters).
- Benchmarks runtime for n = 250 to 4000 to show the O(m x n) growth.

## Algorithm
L[i][j] = L[i-1][j-1] + 1 if a[i] == b[j], else max(L[i-1][j], L[i][j-1])

Time: O(m x n). Space: O(m x n) for the table.

## How to run
Open `index.html` in any browser. No installation or backend needed.

## Author
P Kasi Bala Viswanath Reddy, GR No. 130547, Section 5EN15, Marwadi University
