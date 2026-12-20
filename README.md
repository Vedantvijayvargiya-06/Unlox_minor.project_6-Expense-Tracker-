# Minor Project 6 – Expense Tracker (Flask Mini Project)

A simple and beginner-friendly **Expense Tracker Web Application** developed as **Minor Project 6** using Python and Flask.

This project allows users to record daily expenses, track total spending, filter expenses by category, and view category-wise spending summaries through a clean web interface.

The project demonstrates core Flask concepts, including routing, GET and POST requests, Jinja2 templates, form handling, and input validation.

## Project Overview

| Detail | Information |
|---|---|
| Project Name | Expense Tracker |
| Project Number | Minor Project 6 |
| Project Type | Flask Mini Project |
| Language | Python 3 |
| Framework | Flask |
| Frontend | HTML, CSS, Jinja2 |
| Storage | In-memory storage |
| Developer | Vedant Vijay |
| Submission Date | 24 October 2026 |

## Objectives

- Build a functional web application using Flask.
- Understand Flask routing and request handling.
- Implement GET and POST methods.
- Process HTML form submissions using Flask.
- Validate user inputs and display friendly error messages.
- Display total expenses and category-wise spending summaries.
- Understand how Jinja2 templates connect the frontend with backend logic.

## Features

- **Add Expenses:** Record expenses using title, amount, and category.
- **Running Total:** Automatically calculate total spending.
- **Expense History:** View all recorded expenses in a structured table.
- **Category Filtering:** Filter expenses by Food, Travel, Shopping, Bills, Education, and Other.
- **Category-wise Summary:** View spending totals for individual categories.
- **Input Validation:** Handle blank titles, invalid amounts, zero or negative values, oversized amounts, and invalid categories.
- **Success Confirmation:** Display saved expense details and the updated total.
- **Clear All:** Remove all recorded expenses.
- **About Page:** View project information and available application routes.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Backend programming |
| Flask | Web framework and routing |
| Jinja2 | Dynamic HTML templates |
| HTML5 | Webpage structure |
| CSS3 | Styling and layout |
| Google Colab | Development and demonstration |
| VS Code | Local development environment |

## Project Structure

```text
expense_tracker/
│
├── app.py
├── requirements.txt
├── README.md
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── result.html
│   ├── expenses.html
│   └── about.html
│
└── static/
    └── style.css
```

## Application Routes

The application contains five routes:

| Route | Method | Description |
|---|---|---|
| `/` | GET | Home page with expense form and running summary |
| `/about` | GET | Displays project information |
| `/expenses` | GET | Lists expenses and supports category filtering |
| `/add` | POST | Validates and saves a new expense |
| `/clear` | POST | Clears all recorded expenses |

## How the Application Works

1. **Display Form:** The user opens the home page and enters expense details.
2. **Submit Expense:** The form sends the title, amount, and category to the `/add` route using POST.
3. **Validate Input:** Flask checks the submitted data using the `validate_expense()` function.
4. **Save Expense:** Valid expense details are stored in the application's in-memory list.
5. **Show Result:** The result page displays the saved expense and updated running total.
6. **View Expenses:** Users can open the expense list, filter by category, and review spending summaries.

## Input Validation

The application validates user input before saving an expense.

| Input | Validation |
|---|---|
| Title | Cannot be blank or exceed 50 characters |
| Amount | Must be a valid number |
| Amount | Must be greater than zero |
| Amount | Cannot exceed ₹10,000,000 |
| Category | Must belong to the predefined category list |

Friendly error messages are displayed whenever invalid input is submitted. Jinja2 auto-escaping is also used to display user-entered text safely.

## Testing and Results

The application was tested using Flask's test client and manually through a web browser.

**Testing results reported:**
- All 15 automated checks passed.
- All application routes were tested.
- Valid expense submissions worked correctly.
- Invalid and blank inputs were handled properly.
- Category filtering worked as expected.
- Clear-all functionality worked correctly.
- HTML input was displayed as escaped text.

### Key Test Scenarios

| Test Scenario | Expected Result | Status |
|---|---|---|
| Open application pages | Pages load successfully | Passed |
| Add valid expense | Expense saved successfully | Passed |
| Add invalid amount | Friendly validation error | Passed |
| Submit blank title | Validation error displayed | Passed |
| Filter by category | Matching expenses displayed | Passed |
| Clear all expenses | Expense list becomes empty | Passed |
| Submit HTML tags | Tags displayed safely as text | Passed |

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Vedantvijayvargiya-06/Flask-Expense-Tracker.git
```

### 2. Navigate to the Project Folder

```bash
cd Flask-Expense-Tracker
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**Mac/Linux:**
```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

```text
http://127.0.0.1:5000
```

## Google Colab

The project can also be demonstrated using Google Colab.

1. Upload the `Expense_Tracker_Flask_Colab.ipynb` notebook to Google Colab.
2. Select **Runtime → Run all**.
3. The notebook installs Flask, creates the project files, runs tests, and launches the application inside the notebook.

## Project Limitations and Future Improvements

The current version uses in-memory storage, so expense records are not permanently saved after the application restarts.

Possible future improvements:

- Integrate SQLite or PostgreSQL for permanent data storage.
- Add user registration and login functionality.
- Allow users to edit and delete individual expenses.
- Add monthly and yearly expense reports.
- Introduce charts and graphical spending analysis.
- Improve the application with additional dashboard features.

## Conclusion

The Expense Tracker successfully demonstrates the fundamentals of Flask web development. It implements five working routes, form processing, input validation, dynamic HTML templates, expense calculations, and category-wise filtering.

This mini project provides practical experience with Python Flask and serves as a foundation for developing more advanced web applications.

## Author

**Vedant Vijay**

- GitHub: [Vedantvijayvargiya-06](https://github.com/Vedantvijayvargiya-06)
- LinkedIn: [Vedant Vijay](https://www.linkedin.com/in/vedant-vijay/)

---

⭐ If you find this project useful, consider giving this repository a star!
