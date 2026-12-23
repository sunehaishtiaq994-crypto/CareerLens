CareerLens: Job Market Skills Demand & Salary Analysis System

Course:** DSA Lab Final Project - DSA BED4 FA26
Programming Language: C++
Group: Group 2

**Group Members:**
- Iqra Batool - SP25-BED-046
- Suneha Ishtiaq - SP25-BED-088 


1. Project Description

CareerLens is a command-line application developed in C++ to analyze job-market data and identify patterns in professional skill demand and salary ranges.

The system processes a collection of job records containing job title, industry/category, required skills, experience level and salary range. It calculates skill frequencies, compares salary information across job roles, identifies commonly co-occurring skills, and ranks the most demanded skills and job categories.

The project focuses on implementing data structures and algorithms manually to organize, search, aggregate and analyze the dataset. All core structures are implemented from scratch, not using ready-made STL containers or algorithms for core logic.

 2. Problem Statement

Students and job seekers do not know which skills are actually demanded in the job market and what salary they can expect for different roles. Job advertisements are scattered and difficult to compare.

CareerLens solves this problem by organizing job data, counting skill demand, comparing salaries, and showing which skills appear together, so users can make better career decisions.

 3. Objectives

- To store and manage job records efficiently
- To find which skills are most demanded in the job market
- To compare average, minimum and maximum salary by job category
- To show which skills commonly appear together
- To search jobs by title, category or skill
- To generate a clear analysis report of main findings

4. Main Features

1. Load job records from a sample CSV dataset and validate the input fields
2. Add, update, delete and display job records
3. Search job advertisements by job title, category or required skill
4. Calculate how frequently each skill appears across the dataset
5. Display the top-k most demanded skills using a manually implemented Max Heap
6. Calculate average, minimum and maximum salary for job categories
7. Sort job roles by average salary and skills by demand frequency
8. Build a skill co-occurrence graph showing which skills commonly appear together
9. Use BFS and DFS to explore related skills and identify connected skill groups
10. Compare skill demand across job categories or experience levels
11. Generate a text-based analysis report containing the main findings

## 5. Data Structures Used and Their Roles

### 1. Dynamic Array (Custom Implementation)
Stores the imported job records and supports resizing, insertion, traversal and deletion.

### 2. Hash Table with Separate Chaining
Indexes skills and job titles for fast lookup and frequency counting. Collisions are handled using manually implemented linked-list chains.

### 3. AVL Tree
Stores job records ordered by average salary and supports balanced insertion, searching, deletion and traversal. It keeps the tree balanced so searching remains fast.

### 4. Max Heap / Priority Queue
Maintains the highest-demand skills and returns the top-k results without sorting the entire dataset each time.

### 5. Graph using Adjacency Lists
Models relationships between skills. An edge connects two skills that appear together in the same job advertisement. Edge weight represents co-occurrence frequency.

### 6. Sorting and Searching Algorithms
- **Merge Sort:** Ranks jobs by average salary
- **Quick Sort:** Ranks skills by demand frequency
- **Linear Search:** Locates records by title, category or skill

### 7. Graph Traversal - BFS / DFS
Explores skill relationships to identify connected skill groups and discover skills associated with a selected skill.

## 6. How Data Structures Work Together

1. Import job records into the custom Dynamic Array and validate each record
2. Update the Hash Table as skills are read, maintaining their frequency counts
3. Insert salary summaries in the AVL Tree
4. Use the Max Heap to retrieve the most demanded skills
5. Build the weighted Skill Graph by connecting skills that occur together in the same job
6. Apply graph traversal and sorting algorithms to explore relationships and produce ranked results

## 7. Files in This Repository

| File | Description |
| --- | --- |
| `main.cpp` | Complete implementation of CareerLens in C++ |
| `jobs.csv` | Sample dataset with 15 job records |
| `README.md` | Project explanation and instructions |

## 8. Dataset Format - jobs.csv

```csv
id,title,category,skills,experience,minSalary,maxSalary
1,Data Analyst,IT,Python;SQL;Excel,Entry,80000,120000
- `skills` are separated by `;` e.g. `Python;SQL;Excel`
- `experience` can be `Entry`, `Mid` or `Senior`

## 9. How to Run

*Step 1:* Download / Clone this repository. Keep `main.cpp` and `jobs.csv` in the same folder.

*Step 2:* Compile the code:
g++ main.cpp -o CareerLens
*Step 3:* Run the program:
./CareerLens
On Windows, run `CareerLens.exe`

*Step 4:* Use the menu:
===== CareerLens =====
1.Load CSV 2.Display All 3.Add 4.Update 5.Delete 6.Search
7.Skill Frequency 8.Top-K Skills (Heap) 9.Salary Stats
10.Sort Jobs by Salary (MergeSort) 11.Sort Skills (QuickSort)
12.AVL Inorder 13.Search AVL by Avg Salary 14.Skill Graph
15.BFS 16.DFS 17.Connected Groups 18.Compare Demand
19.Generate Report 0.Exit
## 10. Sample Output

*Top 5 Most Demanded Skills:*
1. SQL - 7 jobs
2. Excel - 6 jobs
3. Python - 5 jobs
4. Communication - 5 jobs
5. Content Writing - 3 jobs
*Salary Stats Example:*
IT | Count: 8 | Avg Salary: 185000
Finance | Count: 2 | Avg Salary: 150000
Marketing | Count: 3 | Avg Salary: 110000
*BFS Example - Related Skills of Python:*
BFS: Python SQL Excel Java API Machine Learning Statistics
## 11. Report Generation

Choose option `19` from the menu to generate `CareerLens_Report.txt`. This file contains skill frequencies and jobs sorted by average salary.

## 12. Conclusion

CareerLens successfully shows which skills are most demanded, how salaries vary across categories, and which skills are learned together. The project demonstrates practical use of Dynamic Array, Hash Table, AVL Tree, Max Heap, Graph, Sorting, BFS and DFS in a real-world problem.
