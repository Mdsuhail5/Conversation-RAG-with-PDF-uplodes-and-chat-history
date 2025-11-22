# RAG Q&A System with PDF Upload and Chat History

A powerful Retrieval-Augmented Generation (RAG) system built with LangChain, Streamlit, and Groq API that allows users to upload PDF documents and have intelligent conversations about their content.

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/streamlit-1.28+-red.svg)
![LangChain](https://img.shields.io/badge/langchain-0.1+-green.svg)

## 🚀 Features

- **📄 PDF Document Processing**: Upload and process multiple PDF files simultaneously
- **🧠 Intelligent Q&A**: Ask questions about your documents using advanced AI
- **💬 Conversation History**: Maintains context across multiple questions in a session
- **🔍 Vector Search**: Fast and accurate document retrieval using embeddings
- **🌐 Web Interface**: User-friendly Streamlit interface
- **⚡ Fast Inference**: Powered by Groq API for lightning-fast responses
- **🔒 Session Management**: Isolated conversations with unique session IDs

## 🛠️ Technology Stack

- **Frontend**: Streamlit
- **LLM Provider**: Groq API (openai/gpt-oss-20b model)
- **Framework**: LangChain
- **Vector Database**: Chroma
- **Embeddings**: HuggingFace all-MiniLM-L6-v2
- **Document Processing**: PyPDF
- **Language**: Python 3.8+

## 📋 Prerequisites

- Python 3.8 or higher
- Groq API key (get one at [console.groq.com](https://console.groq.com))
- HuggingFace token (optional, for embeddings)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd rag-qa-system
   ```

2. **Create virtual environment**
   ```bash
   python -m venv genv
   
   # On Windows
   genv\Scripts\activate
   
   # On macOS/Linux
   source genv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   Copy `.env.example` to `.env` and fill in your API keys:
   ```bash
   cp .env.example .env
   ```
   Then edit `.env` with your actual keys:
   ```env
   LANGCHAIN_API_KEY="your_langchain_api_key_here"
   GROQ_API_KEY="your_groq_api_key_here"  
   HF_TOKEN="your_huggingface_token_here"
   ```

## 🚀 Usage

1. **Start the application**
   ```bash
   streamlit run 4-rag_q&a.py
   ```

2. **Open your browser**
   Navigate to `http://localhost:8501`

3. **Enter your Groq API key**
   Input your API key in the provided field

4. **Upload PDF documents**
   - Click "Choose A PDF file" 
   - Select one or multiple PDF files
   - Wait for processing to complete

5. **Start asking questions**
   - Type your questions in the text input
   - Get AI-powered answers based on your documents
   - Continue the conversation with context awareness

## 📁 Project Structure

```
rag-qa-system/
│
├── 4-rag_q&a.py          # Main application file
├── requirements.txt       # Python dependencies
├── METHODOLOGY.md        # Development methodology
├── README.md            # This file
├── .env                 # Environment variables (create this)
│
├── genv/               # Virtual environment
├── research_papers/    # Sample documents directory
└── temp.pdf           # Temporary file for processing
```

## ⚙️ Configuration

### Chunking Parameters
- **Chunk Size**: 5000 characters
- **Chunk Overlap**: 200 characters
- **Splitting Method**: Recursive Character Text Splitter

### Model Configuration
- **LLM**: openai/gpt-oss-20b (via Groq)
- **Embeddings**: all-MiniLM-L6-v2 (384 dimensions)
- **Vector Store**: Chroma (in-memory)

### Response Settings
- **Max Length**: 3 sentences for concise answers
- **Context Window**: Retrieved document chunks
- **History Integration**: Previous conversation context

## 🔍 How It Works

1. **Document Processing**
   - PDFs are uploaded and text is extracted using PyPDF
   - Text is split into manageable chunks with overlap
   - Chunks are converted to embeddings using HuggingFace model

2. **Vector Storage**
   - Embeddings are stored in Chroma vector database
   - Similarity search enables fast document retrieval

3. **Question Processing**
   - User questions are processed with conversation history
   - Relevant document chunks are retrieved
   - Context is provided to the LLM for answer generation

4. **Response Generation**
   - Groq API generates contextual answers
   - Chat history is maintained for follow-up questions
   - Session management ensures user isolation

## 🔧 Customization

### Changing the LLM Model
```python
llm = ChatGroq(groq_api_key=api_key, model="your-preferred-model")
```

### Adjusting Chunk Size
```python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=3000,  # Adjust as needed
    chunk_overlap=150
)
```

### Modifying System Prompts
```python
system_prompt = (
    "Your custom system prompt here..."
)
```

## 📈 Performance Optimization

- **Caching**: Implement embedding caching for repeated documents
- **Batch Processing**: Process multiple documents simultaneously
- **Memory Management**: Clear vector stores between sessions
- **API Optimization**: Implement request batching for Groq API

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

