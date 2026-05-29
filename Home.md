# Project Journal

---

## 📅 May 25, 2026
### Project: Nonogram Solver
team name : sophie
a system that takes row and column clues as inputs to solve a Nonogram puzzle. The project is split into two core components:
1. **Generator:** Extracts or prepares the row and column clues.
2. **Solver:** Processes the clues to accurately solve the puzzle.

---

## 📅 May 26, 2026
### Topic: Machine Learning (ML) Fundamentals
Unlike traditional programming where an input and a program yield an output, Machine Learning predicts the underlying program by analyzing given inputs and outputs.

#### **Mathematical Analogy**
Using a basic linear equation:
$$f(x) = w_1 + w_2(x)$$

* **Inputs & Outputs ($x, y$):** Act as the known constants during the training phase.
* **Weights ($w_1, w_2$):** Act as the variables. The system continuously adjusts these weights based on the output errors until the mathematical model accurately predicts the correct results.

#### **Classification Example: Apple vs. Orange**
To differentiate between fruits, the model looks at specific **features** (the $w$ factors):
* Weight
* Color
* Shape

#### **Data Lifecycle**
To successfully build an ML model, the dataset is divided into three distinct sets:
* **Train:** Used to teach the model.
* **Validation:** Used to fine-tune the model's parameters and prevent overfitting.
* **Testing:** Used to evaluate the final performance on unseen data.
---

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

## 📅 May 28,2026

# Presentation Tips

- Contrast of slides is important.
- Make sure all points are clearly visible.
- Add relevant images.
- Do not write full sentences on slides.
- Slides should be understood only after you explain them.
- Main focus should be on the presenter, not the slides.
- Slides should support your explanation.

---
# Open Source Contribution Process

## 1. Selecting an Organization
- Choose an organization based on your interest.
- Understand the domain and programming language used.

## 2. Search for Active Projects
- Check whether the project is active.
- See if maintainers are accepting and merging pull requests.
- Start contributing using `good first issues`.

## 3. Read Documentation
- Read contribution guidelines carefully.
- Understand the project documentation.

## 4. Setup Environment
- Install required tools and dependencies.
- Setup the project locally on your system.

## 5. Explore the Project
- Understand the project structure.
- Read the code and understand how it works.

## 6. Understanding Issues
- Pick beginner-friendly issues.
- Try to understand the problem clearly.

## 7. Reproduce the Bug
- Run the project and recreate the issue locally.
- Understand why the bug is happening before fixing it.
