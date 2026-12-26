# Regex2Code — Automata & Code Optimization Lab

A web-based Compiler Design project that combines **automata construction, intermediate code generation, and compiler optimization** in one application.

Regex2Code provides an interactive environment for exploring how regular expressions can be converted into finite automata and how arithmetic expressions can be transformed into intermediate code and optimized using fundamental compiler techniques.

## Features

### 1. Automata Lab
- Convert regular expressions into Deterministic Finite Automata (DFA).
- Test input strings against the generated automata.
- Explore the relationship between regular expressions and finite-state machines.

### 2. Code Generation Lab
- Generate Three-Address Code (TAC) from arithmetic expressions.
- Represent expressions as intermediate instructions.
- Provide a foundation for understanding compiler intermediate representations.

### 3. Code Optimization Lab
Implements four fundamental compiler optimization techniques:

- **Constant Folding:** Evaluates constant expressions at compile time.
- **Constant Propagation:** Replaces variables with known constant values.
- **Dead Code Elimination:** Removes computations whose results are never used.
- **Common Subexpression Elimination:** Avoids redundant computations by reusing previously computed expressions.

### 4. Web Interface
- Interact with automata and code optimization functionality through a Flask-based web application.
- Submit expressions and inspect generated intermediate code.
- Organize compiler concepts into dedicated interactive modules.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation and compiler logic |
| Flask | Web application and API integration |
| Regular Expressions | Pattern processing and automata construction |
| Three-Address Code | Intermediate code representation |
| HTML, CSS, JavaScript | Web interface |
| Python `unittest` | Automated testing |

## Project Architecture

The application is organized around two primary modules:

- **Automata Lab:** Regular expression processing, DFA construction, and string validation.
- **Code Optimization Lab:** Three-Address Code generation and optimization passes.

The Flask application connects the user interface to the underlying compiler functionality.

## Getting Started

### Prerequisites
- Python 3.10 or a compatible version supported by the project
- Git
- A web browser

### Installation

Clone the repository:

```bash
git clone https://github.com/infantojohn/regex2code.git
cd regex2code
```

Create and activate a virtual environment.

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies using the project's dependency file, if provided:

```bash
pip install -r requirements.txt
```

If the repository does not contain `requirements.txt`, install the dependencies specified by the project before proceeding.

### Run the Application

Start the Flask application using its actual entry-point filename. For example, if the entry point is `app.py`:

```bash
python app.py
```

Open the local address printed in the terminal, typically:

```text
http://127.0.0.1:5000
```

## Running Tests

Run the project's unit tests from the repository root:

```bash
python -m unittest discover -s tests -v
```

The test suite can be used to validate implemented compiler functionality and optimization behavior.

## Learning Outcomes

This project demonstrates practical application of:

- Regular expressions and finite automata.
- Intermediate code generation.
- Compiler optimization algorithms.
- Python application development and Flask integration.
- Modular software design and unit testing.

## Future Enhancements

- Visual DFA state-transition diagrams.
- Step-by-step visualization of compiler optimization passes.
- Before-and-after comparisons of generated intermediate code.
- Expanded test coverage for complex expressions and edge cases.
- Support for additional compiler analysis and optimization techniques.

## Author

**Infanto John**  
B.Tech Computer Science and Engineering, VIT Vellore

- GitHub: [@infantojohn](https://github.com/infantojohn)
- Project Repository: [Regex2Code](https://github.com/infantojohn/regex2code)

---

*Developed as a Compiler Design project to explore automata theory, intermediate representations, and code optimization through an interactive application.*
