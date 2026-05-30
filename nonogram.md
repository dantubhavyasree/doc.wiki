# Project Journal

---

## 📅 May 25, 2026
### Project: Nonogram Solver
team name : sophie
* a system that takes row and column clues as inputs to solve a Nonogram puzzle. 
* The project is split into two core components:
1. **Generator:** Extracts or prepares the row and column clues.
2. **Solver:** Processes the clues to accurately solve the puzzle.

## 📅 May 26, 2026
### Project Progress: Nonogram
* **Analysis:** Researched the mechanics of Nonogram puzzles and practiced solving them manually to understand the core rules.
* **Key Finding:** Confirmed that row and column clues are the definitive constraints for solving the grid.
* **Initial Workflow:** Planned a pipeline where a **Generator** extracts clues from an image and feeds them directly into a **Solver**.
* **First Implementation:** Developed an initial solver using a **Backtracking Algorithm**. This method relies on a trial-and-error, guessing mechanics framework to find the solution.

---

## 📅 May 27, 2026
### Project Progress: Shifting to Logic-Based Algorithms
* **Feedback:** Akshon noted that Nonograms can be solved entirely through logic rather than relying on brute-force guessing.
* **Pivot:** Shifted our focus toward finding a deterministic, logical algorithm.
* **Resource:** Akshon recommended researching **Peter Norvig’s Sudoku approach**, which relies on **Constraint Propagation**.
* **Next Steps:** We have started combining constraint propagation concepts with our current project structure to create a smarter, more efficient solver.
