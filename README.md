# Mini-C Compiler with AI Assistant

A web IDE for a small subset of C ("Mini-C"). You write code in a Monaco editor, a hand-written compiler front end in Python checks it (lexer → parser → semantic analysis), and a tree-walking interpreter runs it and shows the output. If the code has errors, one click sends the code and the errors to Gemini, which returns a fixed version with every change marked by a `// FIXED:` comment. You can also describe a program in plain English and let the AI write the Mini-C code for you.

---

## Features

- **Hand-written compiler front end** – no parser generator. A character-by-character lexer and a recursive-descent parser build an AST (abstract syntax tree, a tree that represents the program's structure).
- **Semantic checks** – a symbol table catches undeclared variables, duplicate declarations, wrong `printf` argument counts, unsupported format specifiers (anything other than `%d` / `%i`) and division by a literal `0`.
- **Runs your program** – when compilation succeeds, an AST interpreter executes it and returns everything `printf` printed.
- **Clear error messages** – every error has a line number and a type: `Lexical`, `Syntax`, `Semantic`, `Runtime` or `Internal`. The parser keeps going after an error (error recovery), so you see all problems at once instead of only the first one.
- **AI code generation** – describe what you want ("add two numbers and print the sum") and Gemini writes Mini-C code that follows the language rules.
- **Fix with AI** – sends your code plus the compiler errors to Gemini. Fixed lines come back with `// FIXED:` comments and are highlighted in purple in the editor, and the original code is kept in a collapsible "before fix" panel so you can compare.
- **Three-panel UI** – AI chat on the left, Monaco editor in the middle, output and errors on the right.

## The Mini-C language

Mini-C programs are a flat list of statements. There is no `main()` function.

| Supported | Example |
| --- | --- |
| Integer declarations (with or without a value) | `int x;` &nbsp; `int y = 10;` |
| Assignment | `x = x + 2;` |
| Arithmetic with brackets | `+ - * /` &nbsp; `(a + b) * 2` |
| `if` blocks (can be nested) | `if (x > 5) { printf("%d", x); }` |
| Comparisons | `< > <= >= == !=` |
| `printf` with `%d` / `%i` and normal text | `printf("Sum: %d", x + y);` &nbsp; `printf("%d %d", x, y);` |
| Comments | `// line comment` &nbsp; `/* block comment */` |

Not supported: functions (including `main`), loops (`for`, `while`, `do-while`), `else`, `switch`, arrays, pointers, `return`, negative number literals (write `0 - 5` instead of `-5`), strings outside `printf`, and types other than `int`. The lexer gives a specific message for some of these (arrays, `&`, `#include`, single quotes); the rest show up as syntax errors.

## How it works

```mermaid
flowchart LR
    A[Monaco editor] -->|POST /compile| B[Lexer<br/>lexer.py]
    B -->|tokens| C[Recursive-descent parser<br/>parser.py]
    C -->|AST| D[Semantic analyzer<br/>semantic.py]
    D -->|no errors| E[AST interpreter<br/>executor.py]
    D -->|errors| F[Output panel]
    E -->|printf output| F
    F -->|Fix with AI: POST /fix| G[AI service<br/>ai_service.py]
    H[Chat panel] -->|POST /generate| G
    G -->|OpenAI SDK| I[(Gemini API)]
    G -->|code| A
```

1. **Lexer** (`lexer.py`) – walks the source one character at a time and produces tokens: keywords (`int`, `if`, `printf`), identifiers, numbers, strings, operators and brackets. It skips spaces and comments and tracks line numbers.
2. **Parser** (`parser.py`) – a recursive-descent parser that turns tokens into AST nodes (`Declaration`, `Assignment`, `Printf`, `IfStatement`, `BinaryOp`, `Comparison`, `Number`, `Identifier`). Operator precedence is handled by separate levels: expression (`+ -`), term (`* /`) and factor (numbers, names, brackets). After a syntax error it skips ahead to the next safe point and keeps parsing.
3. **Semantic analyzer** (`semantic.py`) – walks the AST with a symbol table and reports meaning errors. Errors from all phases are merged, sorted by line and de-duplicated.
4. **Executor** (`executor.py`) – if there are no errors, it walks the AST, keeps variable values in a dictionary, evaluates expressions and collects `printf` output. A declared `int` with no value starts at `0`. Division by zero at run time is reported as a `Runtime` error.
5. **AI service** (`ai_service.py`) – calls Gemini (`gemini-3.1-flash-lite-preview`) through the OpenAI Python SDK pointed at Gemini's OpenAI-compatible endpoint. Separate system prompts describe the Mini-C rules for generating and for fixing, and Markdown code fences are stripped from the reply.

## Example

Input (this is also the default program in the editor):

```c
int x = 10;
int y = 20;
int sum;

sum = x + y;

if (sum > 15) {
    printf("%d", sum);
}

printf("%d %d", x, y);
```

Response from `POST /compile`:

```json
{
  "success": true,
  "errors": [],
  "output": "30\n10 20"
}
```

Input with mistakes:

```c
x = 5;
int y = 3
printf("%s", y);
```

Some of the errors the compiler reports:

```text
Line 1  [Semantic] Variable 'x' is not declared. Add 'int x;' before using it
Line 3  [Syntax]   Missing semicolon ';' at end of declaration
Line 3  [Semantic] Unsupported format specifier '%s' in printf. Only %d and %i are supported
```

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Python 3.11+, FastAPI, Uvicorn, Pydantic, python-dotenv |
| Compiler | Plain Python (no external lexer or parser library) |
| AI | OpenAI Python SDK pointed at Google Gemini's OpenAI-compatible API |
| Frontend | React 18, Vite 5, Tailwind CSS 3, `@monaco-editor/react` |

## Project structure

```text
ai_mini_c_compiler/
├── backend/
│   ├── main.py            # FastAPI app and all API routes
│   ├── lexer.py           # Hand-written lexer (tokens + lexical errors)
│   ├── parser.py          # AST node classes + recursive-descent parser
│   ├── semantic.py        # Symbol table, semantic checks, Compiler class
│   ├── executor.py        # Tree-walking interpreter that runs the AST
│   ├── ai_service.py      # Gemini calls for code generation and fixing
│   ├── requirements.txt
│   └── .env.example       # Template for the GEMINI_API_KEY variable
├── frontend/
│   ├── src/
│   │   ├── App.jsx                    # Three-panel layout, compile call
│   │   ├── components/ChatPanel.jsx   # AI code generation chat
│   │   ├── components/CodeEditor.jsx  # Monaco editor, highlights // FIXED: lines
│   │   └── components/OutputPanel.jsx # Output, errors, Fix with AI, before/after view
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── .gitignore
```

## Getting started

### Prerequisites

- Python 3.11 or newer
- Node.js 18 or newer
- A Gemini API key (only needed for the AI features; compiling and running code works without it)

### 1. Backend

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

Copy the example environment file and add your key:

```bash
# Windows
copy .env.example .env
# macOS / Linux
cp .env.example .env
```

```env
GEMINI_API_KEY=your_gemini_api_key
```

> This repo only has a `.gitignore` inside `frontend/`, so nothing stops `backend/.env` from being committed. Keep your key out of Git (or add a root `.gitignore` with `.env` in it).

Start the API:

```bash
python main.py
```

The API runs at `http://localhost:8000`. FastAPI's interactive docs are at `http://localhost:8000/docs`.

### 2. Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The frontend calls the backend at `http://localhost:8000` directly, so keep the backend running on that port.

### Environment variables

| Name | Where | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | `backend/.env` | Key for the Gemini API, used by `/generate` and `/fix` |

## API reference

| Method | Route | What it does |
| --- | --- | --- |
| GET | `/` | Simple "API is running" check |
| POST | `/compile` | Body `{ "code": "..." }`. Returns `success`, a list of `errors` (`line`, `type`, `message`) and the program `output` when it runs |
| POST | `/generate` | Body `{ "prompt": "..." }`. Returns `{ "code": "..." }` written by Gemini |
| POST | `/fix` | Body `{ "code": "...", "errors": "..." }`. Returns `{ "fixed_code": "..." }` with `// FIXED:` comments |
| GET | `/sample-prompts` | A few example prompts for the generator |
| GET | `/health` | Shows whether `GEMINI_API_KEY` is set |

## Testing each phase on its own

Every backend module has a small self-test. Run them from the `backend` folder:

```bash
python lexer.py      # prints the token list for a sample program
python parser.py     # prints the AST
python semantic.py   # runs error cases (undeclared, duplicate, printf mismatch, ...)
python executor.py   # runs sample programs and prints their output
python ai_service.py # calls Gemini (needs GEMINI_API_KEY)
```

## Limitations

- Only the `int` type exists, and all variables share one global scope (a variable declared inside an `if` block is still visible after it).
- Division uses Python's floor division (`//`), so a negative result rounds down (`(0 - 7) / 2` gives `-4`), while C rounds toward zero (`-3`).
- The program is interpreted; no machine code or assembly is produced.
- CORS is open to all origins, which is fine for local development only.
