

## 🌐 Project Overview

This project presents a browser-based intelligent agent designed to explore the classic **Wumpus World** environment. The agent operates using **propositional logic** combined with a **Set-of-Support Resolution Refutation** mechanism to make safe decisions while navigating an uncertain grid.

🔗 Access the Live Demo on Vercel
🎥 View the Detailed Explanation on LinkedIn

---

## 🧠 Core Intelligence Mechanism

Rather than relying on simple reactive rules, this agent functions as a **knowledge-driven system**. It continuously builds and reasons over a logical knowledge base to ensure safe movement, resorting to calculated risk only when no provably safe option exists.

* **Percept Interpretation:**
  Environmental signals such as *Breeze* and *Stench* are converted into logical expressions. For instance, a breeze in a cell implies that at least one adjacent cell contains a pit.

* **CNF Representation:**
  All logical expressions are transformed into **Conjunctive Normal Form (CNF)** before being stored in the knowledge base, ensuring compatibility with resolution-based inference.

* **Resolution-Based Reasoning:**
  Before entering any unexplored cell, the agent attempts to prove its safety by querying the knowledge base (e.g., confirming the absence of pits and the Wumpus). This is done through a resolution refutation process that searches for contradictions.

* **Safety Guarantee:**
  A move is executed only when the system can logically verify that the target cell is safe.

---

## 🎯 Key Features

* **Adjustable Environment:**
  Users can define grid sizes ranging from 3×3 to 8×8. The environment generator ensures the starting region is hazard-free and that the gold remains reachable.

* **Intelligent Arrow Strategy:**
  If the agent determines the exact position of the Wumpus, it fires with certainty. In uncertain scenarios with strong indicators (like stench), it may take a calculated shot. Missed attempts help refine knowledge by eliminating possibilities.

* **Real-Time Monitoring:**
  The interface displays live updates including agent position, current percepts, number of knowledge base clauses, and total inference steps.

* **Path Optimization:**
  A Breadth-First Search (BFS) strategy is used for efficient navigation, especially when returning safely after locating the gold.

---

## 🛠️ Technology Stack

* **Frontend:** HTML5, CSS3 (Vanilla)
* **Logic Implementation:** JavaScript (ES6+)
* **Deployment:** Vercel

---

## 👨‍💻 Developed By

**Muhammad Mursaleen Mustafvi**


