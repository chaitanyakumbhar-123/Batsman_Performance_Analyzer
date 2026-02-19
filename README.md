# 🏏 Batsman Performance Analyzer (LangGraph)

## 📌 Overview
This project is a graph-based cricket analytics workflow built using **LangGraph** that calculates key batting performance metrics such as Strike Rate, Boundary per Ball (BPB), and Boundary Percentage from match statistics.  
It demonstrates how to use a **state-driven workflow (StateGraph)** for modular metric computation.

## 🚀 Features
- Graph-based workflow using LangGraph
- Automated performance metric calculation
- Modular node architecture
- Beginner-friendly Python implementation

## Workflow
<img width="569" height="333" alt="image" src="https://github.com/user-attachments/assets/cf798deb-ab9a-4d11-a258-003263d6e0ea" />

## 🛠️ Tech Stack
- Python
- LangGraph
- Jupyter Notebook
- TypedDict (State Management)

## 📊 Input Parameters
- `runs` – Total runs scored  
- `balls` – Total balls faced  
- `fours` – Number of 4s hit  
- `sixes` – Number of 6s hit  

## 📈 Metrics Calculated
- Strike Rate = (Runs / Balls) × 100  
- Boundary per Ball (BPB) = (Fours + Sixes) / Balls  
- Boundary Percentage = ((4×Fours + 6×Sixes) / Runs) × 100  

