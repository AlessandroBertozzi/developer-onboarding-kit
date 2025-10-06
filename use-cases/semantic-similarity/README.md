# Semantic Similarity with Elasticsearch

This use case demonstrates how to implement semantic similarity search using Elasticsearch and Python. You'll learn how to create vector embeddings, store them in Elasticsearch, and perform similarity searches.

## What is Semantic Similarity?

Semantic similarity measures how similar two pieces of text are in meaning, rather than just matching keywords. For example:
- "dog" and "puppy" are semantically similar
- "buy a car" and "purchase an automobile" are semantically similar

This is achieved by converting text into vector embeddings using machine learning models.

## Technologies Used

- **Docker**: Container platform (see [technologies/docker](../../technologies/docker/README.md))
- **Elasticsearch**: Search and analytics engine (see [technologies/elasticsearch](../../technologies/elasticsearch/README.md))
- **Python**: Programming language for data processing
- **sentence-transformers**: Library for creating text embeddings

## Learning Path

Follow these lessons in order:

1. [**Prepare Technology**](lessons/01-prepare-technology.md) - Setup Docker, Elasticsearch, and Python environment
2. [**Create Dataset with Vectors**](lessons/02-create-dataset.md) - Generate text embeddings using sentence-transformers
3. [**Prepare Elasticsearch Index**](lessons/03-prepare-index.md) - Configure Elasticsearch for vector search
4. [**Index Data**](lessons/04-index-data.md) - Store vectors in Elasticsearch
5. [**Query Data**](lessons/05-query-data.md) - Perform semantic similarity searches

## Quick Start

If you want to run the complete example:

```bash
# 1. Start Elasticsearch
cd ../../technologies/elasticsearch
docker-compose up -d

# 2. Install Python dependencies
cd ../../use-cases/semantic-similarity
pip install -r requirements.txt

# 3. Run the complete pipeline
python code/main.py
```

## Project Structure

```
semantic-similarity/
├── README.md                    # This file
├── requirements.txt            # Python dependencies
├── lessons/                    # Step-by-step lessons
│   ├── 01-prepare-technology.md
│   ├── 02-create-dataset.md
│   ├── 03-prepare-index.md
│   ├── 04-index-data.md
│   └── 05-query-data.md
└── code/                       # Code examples
    ├── main.py                 # Complete pipeline
    ├── create_vectors.py       # Generate embeddings
    ├── setup_index.py          # Create Elasticsearch index
    ├── index_data.py           # Index vectors
    └── search.py               # Search functionality
```

## Prerequisites

- Basic Python knowledge
- Understanding of REST APIs
- Familiarity with JSON format

## Learning Objectives

By the end of this use case, you will be able to:
- Generate vector embeddings from text
- Configure Elasticsearch for vector similarity search
- Index and query vectors efficiently
- Build a semantic search application
