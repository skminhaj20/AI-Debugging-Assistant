# AI Debugging Assistant

An AI-powered debugging assistant that helps programmers understand and fix coding errors using Google's Gemini API.

Instead of simply providing a corrected piece of code, the assistant is designed to make debugging easier for beginners by explaining **what went wrong, why it went wrong, and how to fix it**.

---

## 1. Project Description

The **AI Debugging Assistant** is a Python-based application that uses Google's Gemini API to analyze programming code and debugging problems.

The user can provide code containing an error or describe a programming issue. The assistant analyzes the input and provides:

- Identification of the problem
- A beginner-friendly explanation
- A suggested fix
- Suggestions for improving the code
- Possible mistakes or edge cases
- Additional guidance when required

The main goal of this project is not only to fix code but also to help beginners understand their mistakes and learn from them.

---

## 2. Key Features

### 2.1 Error Analysis
Analyzes the provided code and identifies possible syntax, logical, or implementation errors.

### 2.2 Beginner-Friendly Explanation
Explains the problem in simple language so that users can understand what went wrong.

### 2.3 Code Fix Suggestions
Provides a corrected version or suggests changes required to fix the problem.

### 2.4 Improvement Suggestions
Suggests better approaches, coding practices, or possible optimizations.

### 2.5 Learning-Oriented Responses
The assistant focuses on explaining the reasoning behind the fix rather than only returning code.

### 2.6 Gemini-Powered
Uses Google's Gemini generative AI models to analyze and respond to debugging queries.

### 2.7 Configurable Model Settings
Model parameters such as temperature, top-p, and maximum output tokens can be configured through the project configuration file.

---

## 3. How It Works

The general workflow of the application is as follows:

```text
User provides code / debugging problem
              ↓
       Input is processed
              ↓
      Debugging prompt created
              ↓
        Gemini API called
              ↓
       AI analyzes the code
              ↓
 ┌────────────────────────────┐
 │ Problem identification     │
 │ Beginner explanation       │
 │ Fix / correction           │
 │ Suggestions / improvements │
 └────────────────────────────┘
              ↓
       Response shown to user
```

---

## 4. Project Structure

```text
GenAi_project/
│
├── apps/
│   └── debugging_assistant/
│       ├── __init__.py
│       ├── app.py
│       └── prompts.py
│
├── config/
│   ├── __init__.py
│   ├── config.yaml
│   └── model_config.py
│
├── utils/
│   ├── __init__.py
│   ├── debugging_helper.py
│   ├── itinerary_helper.py
│   ├── llm_client.py
│   ├── mcp_helper.py
│   ├── text_helpers.py
│   │
│   └── prompts/
│       ├── __init__.py
│       ├── debugging_prompt.json
│       ├── itinerary_prompt.json
│       └── mcp_generator_prompt.json
│
├── .gitignore
├── __init__.py
├── list_models.py
├── main.py
├── README.md
├── requirements.txt
├── rough.py
└── template.py
```

> **Note:** The `myenv/` virtual environment and `.env` file are intentionally excluded from the repository.

---

## 5. Technologies Used

- Python
- Google Gemini API
- Google GenAI Python SDK
- Pydantic
- PyYAML
- python-dotenv
- JSON
- Git
- GitHub

---

## 6. Configuration

The application configuration is stored in:

```text
config/config.yaml
```

### 6.1 Example Configuration

```yaml
model:
  name: "YOUR_GEMINI_MODEL"
  temperature: 0.4
  top_p: 1.0
  max_output_tokens: 2048

debugging_app:
  explanation_language: "en"
  max_code_chars: 4000
```

The configuration allows model behavior to be adjusted without changing the main application code.

### 6.2 Configuration Parameters

| Parameter              | Description                                        |
|-------------------------|----------------------------------------------------|
| `name`                  | Gemini model used by the application               |
| `temperature`            | Controls the randomness of the generated response  |
| `top_p`                  | Controls the range of token choices during generation |
| `max_output_tokens`      | Maximum length of the generated response            |
| `explanation_language`   | Language used for explanations                      |
| `max_code_chars`         | Maximum amount of code accepted for analysis        |

---

## 7. Environment Variables

The Gemini API key is stored in a `.env` file.

Create a file named `.env` in the project root and add:

```env
GEMINI_API_KEY=your_api_key_here
```

> **Important:** Never upload your real API key to GitHub. The `.env` file is excluded using `.gitignore`.

---

## 8. Installation

### 8.1 Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Debugging-Assistant.git
```

Move into the project directory:

```bash
cd AI-Debugging-Assistant
```

### 8.2 Create a Virtual Environment

```bash
python -m venv myenv
```

### 8.3 Activate the Virtual Environment

For Windows PowerShell:

```bash
myenv\Scripts\Activate.ps1
```

### 8.4 Install Dependencies

```bash
pip install -r requirements.txt
```

### 8.5 Configure the API Key

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

---

## 9. Running the Project

After activating the virtual environment and configuring the API key, run:

```bash
python main.py
```

The application will process the debugging request and generate an AI-powered response.

---

## 10. Example

### 10.1 Input

```python
numbers = [1, 2, 3, 4, 5]

for i in range(len(numbers) + 1):
    print(numbers[i])
```

### 10.2 AI Debugging Assistant Response

The assistant identifies that the loop goes beyond the valid index range of the list.

It then provides:

- The reason for the error
- A beginner-friendly explanation
- A corrected version of the code
- Suggestions for avoiding similar indexing errors

This makes the project useful not only for debugging but also for learning programming concepts.

---

## 11. Project Goals

The project was designed with the following goals:

- Make debugging easier for beginners
- Explain errors instead of simply correcting them
- Provide practical fixes and suggestions
- Use generative AI to assist with programming problems
- Create a modular and maintainable Python project structure
- Keep model configuration separate from application logic
- Help users learn from their programming mistakes

---

## 12. Security

The project follows basic security practices:

- API keys are stored in `.env`
- `.env` is excluded from Git using `.gitignore`
- The Python virtual environment is excluded from Git
- Sensitive credentials should never be committed to the repository