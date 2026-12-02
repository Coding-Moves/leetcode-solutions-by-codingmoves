# Contributing a LeetCode solution

This repository is a Python learning archive. Contributions should help a
learner understand a problem-solving pattern, not just provide an answer.

## Before you start

1. Search the relevant difficulty folder for the LeetCode problem number so a
   duplicate solution is not added by accident.
2. Read the original problem and its rules on LeetCode. Do not copy its full
   statement, examples, or editorial into this repository.
3. Work only with code you are allowed to share. The repository code is under
   the [MIT License](LICENSE); LeetCode's problem material has its own terms.

## Solution format

Create or update the directory for the problem under the existing `Eassy`,
`Medium`, or `Hard` folders. `Eassy` is the repository's current legacy folder
name; do not rename it as part of an individual solution PR.

Each problem directory should contain:

- a `Solution.py` (or clearly named Python solution file) with runnable code;
- a short `README.md` containing the LeetCode link, a brief original summary,
  assumptions, approach, and time and space complexity;
- tests or sample checks when practical, especially when an edge case is easy
  to get wrong.

Use a brief summary in your own words and link to LeetCode instead of copying
the full problem statement. Explain a brute-force approach only when it helps
show why the chosen approach is better.

## Review checklist

Before opening a pull request:

- run the Python file with its sample input or focused checks;
- confirm the problem number, title, difficulty folder, and LeetCode link;
- check that the complexity claim matches the implementation;
- explain the approach in plain language and include important edge cases.

Keep pull requests focused on one solution or one tightly related correction.
For broader project questions, open an issue in this repository.
