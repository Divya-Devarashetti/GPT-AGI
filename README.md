# Vennichat.ai – AI-Powered Selenium Code Generator

https://github.com/user-attachments/assets/1ef9f4cd-cb4f-455d-86b9-37f2f56aa775


## Project Overview

Vennichat.ai is a Python-based AI chatbot application developed using Tkinter and the OpenAI API.

The application allows users to enter automation requests through a simple chatbot interface. The AI model generates Python Selenium automation code based on the user's instructions.

The generated Python code can be saved as a Python file for further review and execution.

## Project Objectives

- Build a desktop chatbot using Python Tkinter.
- Integrate an AI language model using the OpenAI API.
- Accept automation requests from users.
- Generate Selenium Python scripts using AI.
- Save generated code into a Python file.
- Explore browser automation using Selenium WebDriver.

## Technologies Used

- Python
- Tkinter
- OpenAI API
- Selenium
- Subprocess
- OS module
- Visual Studio Code

## Project Structure

```text
vennichat-ai/
│
├── main.py
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
│
└── generated/
    └── MLfile.py
```

## Features

1. Desktop chatbot interface using Tkinter.
2. User input through a text field.
3. AI-powered Python Selenium code generation.
4. Generated code saved as a Python file.
5. Chrome browser automation support through Selenium.

## How the Application Works

1. The user opens the Vennichat.ai desktop application.
2. The user enters a browser automation request.
3. The request is sent to the OpenAI model.
4. The AI generates Selenium Python code.
5. The generated code is saved in a Python file.
6. The user can review and run the generated code.

## Installation

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the project folder

```bash
cd vennichat-ai
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure your OpenAI API key

Create a `.env` file based on `.env.example` and add your API key.

Never upload your real API key to GitHub.

### Step 5: Run the application

```bash
python main.py
```

## Example User Request

```text
Open Google Chrome and navigate to Google.
```

The AI can generate a Selenium Python script to perform the requested browser automation.

## Security Considerations

- Keep your OpenAI API key private.
- Review AI-generated Python code before executing it.
- Do not automatically execute untrusted generated code.
- Use a separate, restricted environment for browser automation.

## Future Improvements

- Improve the chatbot interface.
- Add conversation history.
- Support more browser automation tasks.
- Add generated-code preview and editing.
- Add error handling and execution logs.
- Add safer execution controls for generated scripts.

## Author

Divya Devarashetti

Developed as a Python and AI automation learning project.
