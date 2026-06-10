# Enterprise AI Tutor System

## Overview

The Enterprise AI Tutor System is an intelligent command-line tutoring application that combines multiple Artificial Intelligence concepts into a single adaptive learning platform.

The system teaches mathematics topics using:

* Knowledge Representation with a Curriculum DAG
* Bayesian Knowledge Tracing (BKT)
* A* Search Path Planning
* Constraint Satisfaction (CSP)
* Intelligent Question Generation
* Adaptive Student Modeling

The tutor continuously estimates student mastery, selects optimal learning paths, generates personalized questions, and prevents cognitive overload.

---

# Features

## 1. Curriculum Knowledge Graph (CO1)

The curriculum is represented as a Directed Acyclic Graph (DAG).

Example:

Addition
├── Subtraction
├── Multiplication
└── Division
└── Fractions
└── Basic Algebra
└── Linear Equations
└── Quadratic Equations

Each topic contains:

* Topic ID
* Topic Name
* Prerequisites
* Difficulty Level
* Bayesian Knowledge Tracing Parameters

This structure ensures students learn concepts in the correct order.

---

## 2. Intelligent Question Generation

Questions are generated dynamically using the Factory Design Pattern.

Supported topics:

### Arithmetic

* Addition
* Subtraction
* Multiplication
* Division

### Algebra

* Basic Algebra
* Linear Equations
* Quadratic Equations

### Fractions

* Fraction Recognition

Every question is generated randomly, providing a unique learning experience.

---

## 3. Bayesian Knowledge Tracing (BKT)

The system estimates how well a student knows each topic.

For every topic:

* P(Know) = Probability student understands topic
* P(Transit) = Learning rate
* P(Guess) = Probability of guessing correctly
* P(Slip) = Probability of making a mistake despite knowing

After every answer:

1. Student response is evaluated.
2. BKT updates mastery probability.
3. Mastery score is recalculated.

Example:

Before Question:
P(Know) = 30%

Student answers correctly

After Update:
P(Know) = 71%

---

## 4. Two-Factor Mastery System

A topic is considered mastered only when BOTH conditions are satisfied:

### Condition 1

Mastery Probability ≥ 85%

### Condition 2

At least 3 Correct Answers

Example:

Probability = 92%
Correct Answers = 2

Result:
❌ Not Mastered

Probability = 92%
Correct Answers = 3

Result:
✅ Mastered

This prevents accidental mastery through lucky guesses.

---

## 5. A* Search Curriculum Navigation (CO2)

The system uses the A* Search Algorithm to determine the optimal learning path.

Benefits:

* Finds shortest prerequisite path
* Skips already mastered topics
* Automatically guides progression

Example:

Goal:
Quadratic Equations

Generated Path:

Addition
→ Multiplication
→ Division
→ Fractions
→ Basic Algebra
→ Linear Equations
→ Quadratic Equations

---

## 6. Constraint Satisfaction System (CO3)

The CSP Controller prevents cognitive overload.

Constraints:

### Cognitive Load Constraint

Maximum Load = 35

Every question contributes:

Difficulty 1 → Load +1

Difficulty 5 → Load +5

If limit exceeded:

CSP Violation:
Maximum cognitive load exceeded

---

### Frustration Constraint

Maximum Consecutive Failures = 5

If violated:

CSP Violation:
Frustration limit exceeded

The session terminates to encourage rest and recovery.

---

## 7. Adaptive Dialogue Manager (CO4 & CO6)

The Dialogue Manager acts as the system controller.

Responsibilities:

* Goal Selection
* Question Presentation
* Answer Evaluation
* BKT Updates
* CSP Monitoring
* Learning Path Navigation

Example Session:

[Focus: Addition | Mastery: 30.0% | Correct: 0/3]

AI:
What is 5 + 7?

You:
12

Correct!

Mastery Updated:
71%

---

# Architecture

System Components:

CLIDialogueManager
│
├── AITutorService
│
├── CurriculumDAG
│
├── StudentModelBKT
│
├── AStarNavigator
│
├── CSPController
│
└── ContentFactory

Each module follows the Single Responsibility Principle and can be independently extended.

---

# AI Concepts Demonstrated

| Course Outcome | Implementation                     |
| -------------- | ---------------------------------- |
| CO1            | Knowledge Representation using DAG |
| CO2            | A* Search Algorithm                |
| CO3            | Constraint Satisfaction Problem    |
| CO4            | Utility-Based Decision Flow        |
| CO5            | Bayesian Knowledge Tracing         |
| CO6            | Integrated Hybrid AI Architecture  |

---

# Running the Project

## Prerequisites

Python 3.8+

Required libraries:

* heapq
* random
* re
* logging
* dataclasses
* typing

All are included in Python's standard library.

---

## Execute

```bash
python ai_tutor.py
```

---

# Example Workflow

Step 1:
Select a learning goal

Example:

quad_eq

Step 2:
System computes optimal path

Step 3:
Questions are generated

Step 4:
Student answers

Step 5:
BKT updates mastery

Step 6:
A* recomputes path

Step 7:
CSP monitors fatigue

Step 8:
Continue until mastery

---

# Future Enhancements

Potential improvements:

* Graphical User Interface (GUI)
* Database Persistence
* Reinforcement Learning for Difficulty Adjustment
* Natural Language Understanding
* Speech-Based Interaction
* Personalized Learning Analytics Dashboard
* Multi-Student Support
* Cloud Deployment

---

# Educational Objective

This project demonstrates how multiple AI techniques can be integrated into a real-world intelligent tutoring system.

The system combines:

* Search
* Probabilistic Reasoning
* Knowledge Representation
* Constraint Satisfaction
* Adaptive Decision Making

to create a fully functional AI-powered learning environment.

---

# Author

Enterprise AI Tutor System

Built for demonstrating practical applications of:

Artificial Intelligence,
Intelligent Tutoring Systems,
Adaptive Learning,
and Hybrid AI Architectures.
