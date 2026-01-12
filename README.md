# Bidirectional SQL ↔ Python Compiler

A college-level academic project that converts SQL queries into equivalent Python code and Python database logic back into SQL. Built to help students understand the relationship between **DBMS queries and programmatic data manipulation**.



##  Why this project?

* To bridge the gap between SQL (declarative) and Python (procedural) logic
* To practice DBMS concepts with real code translation
* To learn basic compiler concepts like parsing and rule-based mapping



##  Features

* 🔄 Bidirectional conversion: SQL ➝ Python & Python ➝ SQL
* 🧾 Supports manual input and file upload
* ⬇️ Downloadable output code
* 🌐 Simple web interface (Flask-based)
* 🎓 Academic-friendly and easy to understand


##  Supported Conversions

### SQL ➝ Python

* `SELECT`
* `INSERT`
* `UPDATE`
* `DELETE`
* `GROUP BY`

### Python ➝ SQL

* Insert/update logic using database cursors
* Condition-based filtering
* Basic aggregation patterns

> ❌ *JOIN and ORDER BY are intentionally excluded to keep the scope academic and focused.*



## Tech Stack

* Backend: Python, Flask
* Frontend: HTML, CSS, Bootstrap
* Database: MySQL / SQLite
* Tools: Git, GitHub, VS Code

##  How it Works (High Level)

1. User inputs SQL or Python code
2. Code is parsed using rule-based logic
3. Keywords and patterns are mapped
4. Equivalent output code is generated
5. User can copy or download the result


##  Project Structure


bidirectional-sql-python-compiler/
│── app.py
│── parser/
│── templates/
│── static/
│── uploads/
│── README.md


##  How to Run Locally

bash
pip install flask
python app.py


Open your browser and go to:

http://127.0.0.1:5000/


##  Academic Relevance

* DBMS: Query formulation and logic
* Python: Backend and data handling
* Compiler Design (Basics): Parsing & translation
* Software Engineering: Modular development

## Future Enhancements

* JOIN, HAVING, ORDER BY support
* AST-based parsing
* Query optimization suggestions
* Pandas-based Python output

