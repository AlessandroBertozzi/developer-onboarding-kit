# Lesson 1: Prepare Technology

In this lesson, you'll set up all the required technologies for semantic similarity search.

## Technologies Overview

### 1. Docker
Docker allows us to run Elasticsearch in a containerized environment without complex installation.

📚 **Reference**: [Docker Technology Guide](../../../technologies/docker/README.md)

### 2. Elasticsearch
Elasticsearch will store our vectors and perform similarity searches.

📚 **Reference**: [Elasticsearch Technology Guide](../../../technologies/elasticsearch/README.md)

### 3. Python
Python will be used to generate embeddings and interact with Elasticsearch.

### 4. OpenAI
We'll use OpenAI's API to generate text embeddings.

## Step 1: Install Docker

Follow the Docker installation guide for your operating system:

- [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
- [Docker Desktop for macOS](https://docs.docker.com/desktop/install/mac-install/)
- [Docker Desktop for Linux](https://docs.docker.com/desktop/install/linux-install/)

**Verify installation:**

```bash
docker --version
docker-compose --version
```

## Step 2: Start Elasticsearch

Navigate to the Elasticsearch technology folder and start the services:

```bash
cd ../../../technologies/elasticsearch
docker-compose up -d
```

This will start:
- **Elasticsearch** at `http://localhost:9200`
- **Kibana** (UI) at `http://localhost:5601`

**Verify Elasticsearch is running:**

```bash
curl http://localhost:9200
```

You should see a JSON response with cluster information.

## Step 3: Install Python

### Check if Python is installed

```bash
python --version
# or
python3 --version
```

You need Python 3.8 or higher.

### Install Python (if needed)

- **Windows**: Download from [python.org](https://www.python.org/downloads/)
- **macOS**: `brew install python3`
- **Linux**: `sudo apt install python3 python3-pip`

## Step 4: Get OpenAI API Key

1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Sign up or log in
3. Navigate to [API Keys](https://platform.openai.com/api-keys)
4. Click "Create new secret key"
5. Copy and save your API key securely

**Create a `.env` file** in the semantic-similarity folder:

```bash
OPENAI_API_KEY=sk-your-api-key-here
```

⚠️ **Important**: Never commit your `.env` file to git. Add it to `.gitignore`.

## Step 5: Create Python Virtual Environment

Navigate to the semantic similarity use case folder:

```bash
cd ../../../use-cases/semantic-similarity
```

Create and activate a virtual environment:

**Linux/macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

## Step 6: Install Python Dependencies

Create a `requirements.txt` file with the following content:

```text
elasticsearch==8.11.0
openai==1.12.0
python-dotenv==1.0.0
numpy==1.24.3
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

### What are these libraries?

- **elasticsearch**: Official Python client for Elasticsearch
- **openai**: Official OpenAI Python library
- **python-dotenv**: Load environment variables from .env file
- **numpy**: Numerical computing library for array operations

## Step 7: Verify Installation

Create a test script to verify everything works:

**test_setup.py:**

```python
import os
from dotenv import load_dotenv
from elasticsearch import Elasticsearch
from openai import OpenAI

# Load environment variables
load_dotenv()

# Test Elasticsearch connection
es = Elasticsearch(['http://localhost:9200'])
print(f"Elasticsearch connected: {es.ping()}")
print(f"Cluster info: {es.info()['cluster_name']}")

# Test OpenAI connection
client = OpenAI(api_key=os.getenv('OPENAI_API_KEY'))
response = client.embeddings.create(
    input="Hello, world!",
    model="text-embedding-3-small"
)
embedding = response.data[0].embedding
print(f"Embedding dimension: {len(embedding)}")
print(f"Sample embedding (first 5 values): {embedding[:5]}")
```

Run the test:

```bash
python test_setup.py
```

**Expected output:**
```
Elasticsearch connected: True
Cluster info: docker-cluster
Embedding dimension: 1536
Sample embedding (first 5 values): [0.0234, -0.0456, 0.0789, -0.0123, 0.0567]
```

## OpenAI Embedding Models

OpenAI offers several embedding models:

| Model | Dimensions | Cost | Use Case |
|-------|-----------|------|----------|
| `text-embedding-3-small` | 1536 | $0.02/1M tokens | General purpose, cost-effective |
| `text-embedding-3-large` | 3072 | $0.13/1M tokens | Higher quality, better performance |
| `text-embedding-ada-002` | 1536 | $0.10/1M tokens | Legacy model |

We'll use `text-embedding-3-small` for this tutorial.

## Troubleshooting

### Elasticsearch not responding

```bash
# Check if containers are running
docker ps

# Check Elasticsearch logs
docker logs elasticsearch

# Restart Elasticsearch
cd ../../../technologies/elasticsearch
docker-compose restart
```

### OpenAI API errors

```bash
# Check if API key is loaded
python -c "from dotenv import load_dotenv; import os; load_dotenv(); print(os.getenv('OPENAI_API_KEY'))"

# Verify API key is valid at https://platform.openai.com/api-keys
```

### Python dependencies issues

```bash
# Upgrade pip
pip install --upgrade pip

# Install dependencies one by one
pip install elasticsearch
pip install openai
pip install python-dotenv
pip install numpy
```

## Summary

You now have:
- ✅ Docker installed and running
- ✅ Elasticsearch running on port 9200
- ✅ OpenAI API key configured
- ✅ Python environment with required libraries
- ✅ Connection verified between Python, OpenAI, and Elasticsearch

## Next Steps

Move to [Lesson 2: Create Dataset with Vectors](02-create-dataset.md) to learn how to generate text embeddings using OpenAI.
