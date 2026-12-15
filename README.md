
## 📌 Project Overview

This project is a Python-based semantic search application using **ChromaDB** and **Sentence Transformers**. It converts text documents into vector embeddings and stores them in a persistent vector database.

Users can enter a search query, and the application retrieves the most relevant documents based on semantic similarity.

## 🎯 Objectives

- Generate text embeddings using Sentence Transformers.
- Store document embeddings in ChromaDB.
- Perform semantic similarity search.
- Retrieve relevant documents based on user queries.
- Display document metadata and cosine distance.

## 🛠️ Technologies Used

- Python
- ChromaDB
- Sentence Transformers
- all-MiniLM-L6-v2
- Vector Embeddings
- Semantic Search

## ⚙️ Features

- Persistent vector database storage.
- Automatic document embedding generation.
- Semantic search functionality.
- Metadata-based document categorization.
- Cosine similarity-based retrieval.
- Unique document ID management using ChromaDB.

## 📂 Project Structure

```text
ChromaDB-Vector-Search/
│
├── main.py
├── requirements.txt
├── README.md
└── chroma_db/
```

## 📥 Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/ChromaDB-Vector-Search.git
```

**Step 2: Open the project folder**

```bash
cd ChromaDB-Vector-Search
```

**Step 3: Install required libraries**

```bash
pip install chromadb sentence-transformers
```

## ▶️ How to Run

```bash
python main.py
```

Enter a search query when prompted.

Example:

```text
Enter your search query: What is machine learning?
```

## 📊 Sample Output

```text
Documents stored successfully!
Total documents: 10

Enter your search query: What is machine learning?

Most Relevant Documents:

Document ID: doc_2
Document: Machine learning allows computers to learn from data.
Metadata: {'category': 'AI'}
Cosine Distance: 0.xxxx
--------------------------------------------------
```

*Note: The actual ranking and distance values depend on the embedding model and query.*

## 🧠 Working Process

1. Load the Sentence Transformer embedding model.
2. Create a persistent ChromaDB client.
3. Create or access the student_notes collection.
4. Store sample documents with unique IDs and metadata.
5. Generate vector embeddings.
6. Accept a user search query.
7. Convert the query into an embedding.
8. Search for the six most relevant documents.
9. Display matching documents, metadata, and cosine distance.

## 📌 Applications

- Student notes searching.
- Document retrieval systems.
- AI-powered question-answering systems.
- Knowledge management systems.
- Semantic information retrieval.

## 👨‍💻 Author

**Boopathi R**

GitHub: # ChromaDB Vector Search

## 📌 Project Overview

This project is a Python-based semantic search application using **ChromaDB** and **Sentence Transformers**. It converts text documents into vector embeddings and stores them in a persistent vector database.

Users can enter a search query, and the application retrieves the most relevant documents based on semantic similarity.

## 🎯 Objectives

- Generate text embeddings using Sentence Transformers.
- Store document embeddings in ChromaDB.
- Perform semantic similarity search.
- Retrieve relevant documents based on user queries.
- Display document metadata and cosine distance.

## 🛠️ Technologies Used

- Python
- ChromaDB
- Sentence Transformers
- all-MiniLM-L6-v2
- Vector Embeddings
- Semantic Search

## ⚙️ Features

- Persistent vector database storage.
- Automatic document embedding generation.
- Semantic search functionality.
- Metadata-based document categorization.
- Cosine similarity-based retrieval.
- Unique document ID management using ChromaDB.

## 📂 Project Structure

```text
ChromaDB-Vector-Search/
│
├── main.py
├── requirements.txt
├── README.md
└── chroma_db/
```

## 📥 Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/ChromaDB-Vector-Search.git
```

**Step 2: Open the project folder**

```bash
cd ChromaDB-Vector-Search
```

**Step 3: Install required libraries**

```bash
pip install chromadb sentence-transformers
```

## ▶️ How to Run

```bash
python main.py
```

Enter a search query when prompted.

Example:

```text
Enter your search query: What is machine learning?
```

## 📊 Sample Output

```text
Documents stored successfully!
Total documents: 10

Enter your search query: What is machine learning?

Most Relevant Documents:

Document ID: doc_2
Document: Machine learning allows computers to learn from data.
Metadata: {'category': 'AI'}
Cosine Distance: 0.xxxx
--------------------------------------------------
```

*Note: The actual ranking and distance values depend on the embedding model and query.*

## 🧠 Working Process

1. Load the Sentence Transformer embedding model.
2. Create a persistent ChromaDB client.
3. Create or access the student_notes collection.
4. Store sample documents with unique IDs and metadata.
5. Generate vector embeddings.
6. Accept a user search query.
7. Convert the query into an embedding.
8. Search for the six most relevant documents.
9. Display matching documents, metadata, and cosine distance.

## 📌 Applications

- Student notes searching.
- Document retrieval systems.
- AI-powered question-answering systems.
- Knowledge management systems.
- Semantic information retrieval.

## 👨‍💻 Author

**Thibiksha G**

GitHub:https://github.com/Thibiksha

---

⭐ If you find this project useful, consider giving it a star!

---

⭐ If you find this project useful, consider giving it a star!
