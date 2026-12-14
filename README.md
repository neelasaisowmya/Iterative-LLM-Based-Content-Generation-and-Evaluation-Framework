# Iterative LLM Workflow Using LangGraph

## 📌 Project Overview

This project demonstrates an **Iterative LLM Workflow** built using LangChain, LangGraph, and Groq. It generates social media content, evaluates the generated output based on predefined criteria, and improves it using feedback through multiple iterations.

The workflow continues until the content meets the evaluation requirements or reaches the maximum number of iterations.

## 🎯 Objectives

- Generate social media content based on a given topic.
- Evaluate generated content using predefined criteria.
- Provide structured feedback and improvement suggestions.
- Optimize content through an iterative process.
- Use LangGraph to manage workflow execution and conditional transitions.

## 🛠️ Tech Stack

- **Python** – Core programming language
- **LangChain** – LLM integration and structured output
- **LangGraph** – Workflow orchestration and iterative execution
- **Groq** – LLM inference
- **Jupyter Notebook** – Development and experimentation

## ⚙️ Workflow Architecture

1. **Input:** Provide a topic for content generation.
2. **Content Generation:** The LLM generates social media content.
3. **Evaluation:** The evaluator checks the content against predefined criteria.
4. **Feedback:** The evaluator identifies areas for improvement.
5. **Optimization:** The content is refined based on the feedback.
6. **Iteration:** The workflow repeats until approval or the maximum iteration limit is reached.
7. **Final Output:** Returns the optimized content.

## 🔄 Workflow Diagram

```mermaid
flowchart TD
    A[User Input: Topic] --> B[Content Generation]
    B --> C[Content Evaluation]
    C --> D{Approved?}
    D -->|No| E[Feedback and Optimization]
    E --> B
    D -->|Yes| F[Final Content]
    E --> G{Maximum Iterations Reached?}
    G -->|No| B
    G -->|Yes| F
```

## 📂 Project Structure

```text
Iterative-LLM-Workflow/
│
├── iterative_workflow.ipynb
├── README.md
└── .env
```

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Iterative-LLM-Workflow
```

### 2. Install Dependencies

```bash
pip install langchain langgraph langchain-groq python-dotenv
```

### 3. Configure API Key

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Keep your API key private. Do not upload your `.env` file to GitHub.

### 4. Run the Notebook

Open `iterative_workflow.ipynb` using Jupyter Notebook or VS Code and execute the cells in sequence.

## 💡 Example Input

```python
{
    "topic": "Happy New Year",
    "iteration": 0
}
```

## 📊 Key Features

- Automated content generation
- LLM-based content evaluation
- Feedback-driven content optimization
- Iterative execution using LangGraph
- Conditional workflow transitions
- Maximum iteration control

## 📚 Learning Outcomes

- Understanding LangChain and LangGraph fundamentals.
- Building state-based LLM workflows.
- Implementing evaluation and feedback loops.
- Working with structured LLM outputs.
- Understanding iterative AI application development.


⭐ If you find this project useful, consider giving the repository a star!
