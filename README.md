# 🐍 Python Project Template  
A clean, professional reference layout for structuring Python projects.  
Use this repository as a guide when starting new Python applications, libraries, or automation tools.

---

## 📁 Project Structure

```
project-name/
│
├── src/
│   └── project_name/
│       ├── __init__.py
│       ├── main.py
│       └── utils.py
│
├── tests/
│   ├── __init__.py
│   └── test_sanity.py
│
├── .gitignore
├── requirements.txt
├── pyproject.toml
└── README.md
```

### What each folder/file is for

| File/Folder        | Purpose |
|-------------------|---------|
| `src/`            | Contains all source code for the project. |
| `project_name/`   | The main Python package. |
| `__init__.py`     | Makes the folder a Python package. |
| `main.py`         | Example entry point for running the project. |
| `utils.py`        | Example module for helper functions. |
| `tests/`          | All automated tests live here. |
| `.gitignore`      | Prevents committing virtual environments, caches, etc. |
| `requirements.txt`| Lists project dependencies. |
| `pyproject.toml`  | Central config for tools (formatters, linters, packaging). |
| `README.md`       | Documentation for users and contributors. |

---

## 🚀 Getting Started

### 1. Clone the repository

```
git clone https://github.com/your-username/project-name.git
cd project-name
```

### 2. Create and activate a virtual environment

```
python -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows
```

### 3. Install dependencies

```
pip install -r requirements.txt

NOTE: The following python dependencies were included as examples to fill the requirements text file:

1. requests
2. pytest
3. pandas
4. numpy
5. fastapi
6. black
7. ruff
```

---

## ▶️ Running the Project (main.py file is empty as the purpose of this project is to demonstrate project structure)

```
python -m project_name
```

Or run the main file directly:

```
python src/project_name/main.py
```

---

## 🧪 Running Tests

```
pytest
```

---

## 🧱 Why This Structure?

This template follows modern Python best practices:

- `src/` layout prevents import issues  
- Tests are isolated and discoverable  
- Dependencies are explicit and reproducible  
- Tooling is centralized in `pyproject.toml`  
- The project is easy to extend and maintain  

---

## 📌 Notes

- The `venv/` folder should **NOT** be committed.  
- Add new modules inside `src/project_name/`.  
- Add new tests inside `tests/`.  

---

## 📜 License

This project is provided as a public reference template.  
Feel free to copy, modify, and use it in your own projects.
