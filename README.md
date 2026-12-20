# Personal Expense Tracker

A simple and interactive expense tracking web application built with **Python and Streamlit**. It helps users record daily expenses, monitor total spending and visualize category-wise expenditure through interactive charts.

<p align="center">
  <a href="https://personal-expensetracker.streamlit.app/">
    <strong>🚀 Live Demo</strong>
  </a>
</p>

## Features

- **Add Expenses:** Record expenses with amount, category and date.
- **Expense Categories:** Organize spending into Food, Transport, Shopping, Utilities, Entertainment and more.
- **Expense History:** View recorded expenses in a structured table.
- **Total Spending:** Automatically calculate total expenses.
- **Visual Analytics:** Explore category-wise spending through interactive pie charts.
- **Interactive Interface:** Simple and user-friendly Streamlit interface.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Streamlit | Web application interface |
| Pandas | Expense data processing |
| Plotly Express | Interactive data visualization |
| Datetime | Date handling |

## Application Workflow

```text
User Input
    |
    v
Enter Expense Amount
    |
    v
Select Category and Date
    |
    v
Store Expense in Session
    |
    v
Pandas DataFrame
    |
    v
Calculate Total Spending
    |
    v
Generate Category-wise Chart
```

## Project Structure

```text
Personal-Expense-Tracker/
│
├── money.py
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Janarthanana057/Personal-Expense-Tracker.git

cd Personal-Expense-Tracker
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

Activate on Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run money.py
```

The application will open in your browser, usually at:

http://localhost:8501

## Requirements

- Python 3.9 or later
- Streamlit
- Pandas
- Plotly

## Current Data Storage

Expense records are maintained using Streamlit session state. The current version does not use a permanent database, so records are not guaranteed to remain available after a session ends.

## Future Improvements

- Add income tracking.
- Implement persistent storage using SQLite or PostgreSQL.
- Add monthly and yearly expense reports.
- Add budget planning and spending limits.
- Export expense reports to CSV or Excel.
- Add user authentication and personalized dashboards.

## Learning Outcomes

- Built an interactive Python web application using Streamlit.
- Managed structured expense data using Pandas.
- Implemented dynamic calculations and summaries.
- Created interactive financial visualizations using Plotly.
- Practiced Python application development and data handling.

## Author

**Janarthanan S.**

- GitHub: https://github.com/Janarthanana057
- Portfolio: https://janarthanan-vert.vercel.app/

---

If you find this project useful, feel free to explore the repository and share feedback.
