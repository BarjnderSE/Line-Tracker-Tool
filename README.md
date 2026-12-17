# Line-Tracker-Tool
COMP 3110 Software Engineering project: line tracker across file versions, dataset evaluation, and bug-introducing change analysis.
## Team Members
* **[Barjinder Singh]** — Student ID: 110213189
* **[Navprince Singh]** — Student ID: 110210592
* **[Teju Vallabhaneni]** — Student ID: 110126478
<img width="1151" height="647" alt="image" src="https://github.com/user-attachments/assets/e5246ea9-0eb4-4742-bcf6-105cc339f765" />

* ## Introduction
This project introduces a line-tracking tool designed to trace code lines across different versions of a file. Alongside tracking line correspondence, the project evaluates mapping accuracy against a baseline and component variations, and explores historical commit attribution for potential bug-introducing changes.

# Tracking Lines Across File Versions

## Project Overview

Tracking Lines Across File Versions is a software engineering project developed to investigate how source-code lines correspond between two different versions of a program.

When developers modify source code, lines may be added, deleted, modified, or moved. These changes make it difficult to identify the original location of a line in a newer version.

This project develops a Python-based line-tracking system that analyzes two source-code versions and identifies the relationship between their lines.

## Project Objectives

- Track source-code lines across different file versions.
- Identify unchanged, modified, moved, deleted, and added lines.
- Maintain line correspondence even when new lines are inserted.
- Improve matching using contextual and similarity-based techniques.
- Evaluate tracking accuracy against manually prepared ground-truth mappings.
- Investigate historical code changes to identify potential bug-introducing changes.

## What the Project Covers

### 1. Source Code Line Tracking
Developed a line-tracking technique to establish correspondence between old and new source-code versions using line comparison and matching strategies.

### 2. Change Identification
The system addresses different types of source-code changes:

- Unchanged lines
- Modified lines
- Moved lines
- Deleted lines
- Added lines

### 3. Similarity and Context-Based Matching
Explored similarity-based matching and contextual information to improve line correspondence, particularly when source code changes between versions.

### 4. Dataset Development
Created a dataset containing five pairs of historical source-code versions from the Requests open-source Python repository.

Each pair includes:
- Original source file
- Updated source file
- XML ground-truth mapping

The dataset contains 63 ground-truth mapping entries.

### 5. Evaluation and Performance Analysis
Developed an evaluation process to compare predicted line mappings against the ground truth.

The evaluation includes:
- Correct and incorrect predictions
- Overall accuracy
- Individual file-pair performance
- Comparison against a basic diff baseline
- Ablation experiments to examine individual matching components
- Analysis of incorrect predictions and limitations

### 6. Historical Bug-Introducing Change Analysis
Implemented an additional analysis module to investigate historical source-code changes associated with bug fixes.

The module explores potential earlier commits responsible for introducing relevant code, using version-control history and line attribution.

## Experimental Results

The full LineTracker method achieved **90.48% accuracy** on the project's five-pair dataset.

| Evaluation Method | Accuracy |
|---|---:|
| Basic Diff Baseline | 30.16% |
| Full LineTracker Method | **90.48%** |
| Without Context | 88.89% |
| Without Rename Handling | 90.48% |
| Without Move Detection | 90.48% |

The evaluation identified six incorrect mappings out of 63. These errors were analyzed to understand the limitations of source-code line matching.

## Technologies and Concepts

- Python Programming
- Git and Version Control
- XML Ground-Truth Mapping
- Source Code Analysis
- Line Similarity and Matching
- Context-Based Matching
- Software Testing and Evaluation
- Historical Change Analysis

## Project Outcomes

This project demonstrates how source-code analysis techniques can help developers understand code evolution across different versions.

It combines implementation, dataset development, experimental evaluation, performance comparison, error analysis, and historical change investigation in a single software engineering project.

## Academic Information

**Course:** COMP 3110 – Software Engineering  
**Institution:** University of Windsor  
**Project:** Tracking Lines Across File Versions



