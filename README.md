# document-ai-assistant  
# Document AI Assistant

# Project Overview

Document AI Assistant is an AI-powered web application that helps users understand and interact with their documents. Users can select PDF, Word, and Excel files and ask questions about their content. The application uses Google's Gemini AI to generate answers based on relevant information retrieved from the selected document.

# Features

- Supports PDF, Word (`.docx`), and Excel (`.xlsx`, `.xls`, `.xlsm`) files.
- Displays available documents in a sidebar.
- Allows users to select a document.
- Provides an interactive AI chat interface.
- Answers questions based on document content.
- Generates document summaries.
- Uses Gemini API for AI-powered responses.
- Simple and user-friendly interface.

## Technologies Used

**Frontend**
- HTML
- CSS
- JavaScript

**Backend**
- Python
- Flask

**AI Integration**
- Google Gemini API

**Libraries**
- PyPDF
- Python-docx
- OpenPyXL
- Pandas
- xlrd
- Google GenAI
- Python-dotenv

## Project Structure

```text
document-ai-assistant/
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
│
├── documents/
│
├── templates/
│   └── index.html
│
└── static/
    ├── style.css
    └── script.js
```

## Installation and Setup

# 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/document-ai-assistant.git
```

# 2. Open the project folder

```bash
cd document-ai-assistant
```

# 3. Create a virtual environment

```bash
python -m venv .venv
```

# 4. Activate the virtual environment

Windows:

```powershell
.venv\Scripts\activate
```

# 5. Install dependencies

```bash
pip install -r requirements.txt
```

# 6. Configure Gemini API Key

Create a `.env` file in the project root directory and add:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_supported_gemini_model
```

Get your API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

# 7. Add documents

Place your PDF, Word, or Excel files inside the `documents` folder.

# 8. Run the application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

# How to Use

1. Start the Flask application.
2. Open the application in your browser.
3. Select a document from the sidebar.
4. Enter a question about the selected document.
5. Click Send.
6. View the AI-generated response.

# Future Enhancements

- Support for more document formats.
- Improved semantic search using vector embeddings.
- Chat history and conversation management.
- OCR support for scanned PDF documents.
- Improved document retrieval and response accuracy.

## Author

BINDU B R

MCA
