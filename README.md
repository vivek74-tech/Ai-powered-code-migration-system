# 🚀 AI-Powered Code Migration System

An intelligent, AI-powered code migration system that automatically converts source code from one programming language to another using Large Language Models (LLMs).

The system helps developers migrate code efficiently, reduce manual effort, and understand converted code through AI-generated explanations and validation.

## 📌 Project Overview

The **AI-Powered Code Migration System** is designed to automate the process of converting code between programming languages.

It uses AI models through **Ollama** to generate target-language code while providing explanations and code validation.

For example:
- Python → C++
- C++ → Python

The system aims to make code migration faster, easier, and more accessible for developers and students.

## ✨ Key Features

- 🤖 **AI-Based Code Conversion:** Converts source code into the target programming language using AI.
- 🔄 **Multi-Language Migration:** Supports language-to-language code conversion.
- ⚡ **Ollama Integration:** Runs supported local AI models for code generation.
- 📝 **AI Code Explanation:** Provides explanations of converted code.
- 🔍 **Code Validation:** Validates generated code to identify errors.
- 🛠️ **Automated Error Repair:** Attempts to fix generated code when validation fails.
- 📡 **Streaming Responses:** Supports real-time streaming of conversion results.
- 💻 **User-Friendly Interface:** Simple interface for submitting and viewing code.

## 🏗️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| AI Integration | Ollama |
| AI Model | Qwen2.5-Coder |
| Code Validation | Validator Service |
| Programming Languages | Python, C++ |
| Version Control | Git & GitHub |

## 📂 Project Structure

```text
AI-Powered-Code-Migration-System/
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   └── services/
│
├── converter-service/
│   └── AI code conversion
│
├── frontend/
│   ├── src/
│   ├── components/
│   └── pages/
│
├── model-training/
│   └── Model and adapter resources
│
├── validator-service/
│   └── Code validation
│
├── worker-launcher/
│   └── Worker execution
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/vivek74-tech/ai-code-migration-one-command.git
```

### 2. Navigate to the Project

```bash
cd ai-code-migration-one-command
```

### 3. Install Dependencies

Install backend dependencies:

```bash
cd backend
npm install
```

Install frontend dependencies:

```bash
cd ../frontend
npm install
```

### 4. Install Ollama

Download Ollama:

https://ollama.com/download

Verify installation:

```bash
ollama --version
```

### 5. Download the AI Model

```bash
ollama pull qwen2.5-coder:1.5b
```

Start Ollama:

```bash
ollama serve
```

### 6. Configure Environment Variables

Configure the required environment variables according to your backend configuration.

Example:

```env
OLLAMA_MODEL=qwen2.5-coder:1.5b
```

### 7. Run the Application

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend in another terminal:

```bash
cd frontend
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 🔄 How It Works

1. User enters source code.
2. User selects the source and target programming languages.
3. Backend receives the migration request.
4. Ollama processes the code using the selected AI model.
5. AI generates the target-language code.
6. Validator checks the generated code.
7. If errors are detected, the system attempts automated repair.
8. Converted code and AI-generated explanations are returned to the user.

## 💡 Example

**Input: Python**

```python
n = int(input("Enter a number: "))

if n % 2 == 0:
    print("Even")
else:
    print("Odd")
```

**Expected Output: C++**

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter a number: ";
    cin >> n;

    if (n % 2 == 0) {
        cout << "Even";
    } else {
        cout << "Odd";
    }

    return 0;
}
```

## 🎯 Project Objectives

- Automate source code migration.
- Reduce manual code conversion effort.
- Improve developer productivity.
- Generate understandable code explanations.
- Detect and repair common conversion errors.
- Explore the practical use of locally running AI models in software development.

## 🔮 Future Enhancements

- Support additional programming languages.
- Improve AI conversion accuracy.
- Optimize AI response and generation speed.
- Add more advanced code validation techniques.
- Improve automated error correction.
- Integrate additional specialized code-generation models.

## 👨‍💻 Developer

**Vivek Patel**

Computer Science and Engineering

GitHub: https://github.com/vivek74-tech

## ⭐ Support

If you find this project useful, please give it a ⭐ on GitHub.

Contributions, suggestions, and feedback are welcome!

---

**AI-Powered Code Migration System — Making Code Migration Smarter with AI.**
