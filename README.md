# CODSOFT Tasks

A collection of three beginner-to-intermediate Python projects built as part of the CodSoft internship. Each project is a small web app: the logic runs in Python (Flask) on the server, and the browser provides the interface.

***

## Projects

| Project | What it does | Folder |
|---|---|---|
| Calculator | Performs addition, subtraction, multiplication, and division through a keypad-style interface | `Calculator` |
| Password Generator | Generates strong random passwords with a chosen length and character types | `PASSWORD GENERATOR` |
| Rock-Paper-Scissors Game | Play against the computer with live score tracking across rounds | `Rock-Paper-Scissors Game` |

***

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| Backend framework | Flask 3.1.3 |
| Python libraries | `secrets`, `random`, `string` (standard library) |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Fonts | Google Fonts |

No database and no JavaScript frameworks are used. The only external dependency is Flask.

***

## Project Details

### 1. Calculator

- Phone-style keypad with a live display and running expression
- Addition, subtraction, multiplication, and division, all calculated in Python
- Handles division by zero and invalid input with clear on-screen messages
- Supports chained operations, backspace, clear, percent, and keyboard input

### 2. Password Generator

- Adjustable length from 4 to 64 characters using a thermometer-style control with `−` and `+` buttons
- Choose lowercase, uppercase, numbers, and symbols, with an option to skip lookalike characters (`0`, `O`, `1`, `l`, `I`)
- Uses Python's cryptographically secure `secrets` module
- Guarantees at least one character from every selected type
- Strength rating based on the character types actually used and how many characters are unique, not on length alone
- One-click copy to clipboard

### 3. Rock-Paper-Scissors Game

- The computer's move is chosen randomly in Python
- A `judge()` function decides the winner (rock beats scissors, scissors beats paper, paper beats rock)
- Wins, losses, ties, and rounds played are tracked in the Flask session
- Reset button to start a fresh game

***

## How to Run

Each project runs the same way. You need Python 3 installed.

### Step 1: Open a terminal inside the project folder

Choose the folder that contains `app.py`:

```bash
cd "Calculator"
```

### Step 2: Install the dependency

```bash
pip install -r requirements.txt
```

### Step 3: Start the server

```bash
python app.py
```

### Step 4: Open the app in your browser

Go to [http://127.0.0.1:5000](http://127.0.0.1:5000).

Press `Ctrl + C` in the terminal to stop the server.

To run a different project, repeat the steps from its own folder. Only one project can use port 5000 at a time.

***

## Project Structure

Each project follows the same layout:

```text
project-folder/
├── app.py              # Flask backend and all Python logic
├── requirements.txt    # Python dependencies
└── templates/
    └── index.html      # Frontend (HTML, CSS, JavaScript)
```

***

## Author

**Lavanya Datir**  
GitHub: [datirlavanya-lang](https://github.com/datirlavanya-lang)

***

### What changed

- Converted your plain-text tables into proper Markdown tables so GitHub renders them as tables instead of run-together lines.
- Added clear `##` and `###` headings, horizontal rules, and numbered run steps.
- Wrapped every terminal command in its own `bash` code block so it displays as copyable code.
- Indented the project structure inside a `text` code block so the tree characters align correctly.
- Kept the local URL as a clickable Markdown link outside the code blocks.
- Standardized spacing, capitalization, and list punctuation throughout.

One thing to verify: your folder is named `PASSWORD GENERATOR` with a space and capitals. Since the `cd` command uses quotes, it will work, but renaming it to something like `password-generator` is safer for future scripts and URLs.
