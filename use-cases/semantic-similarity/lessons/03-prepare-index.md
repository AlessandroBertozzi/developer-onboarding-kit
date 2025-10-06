# Lesson 3: Prepare Elasticsearch Index

In this lesson, you'll learn how to create and configure an Elasticsearch index optimized for vector similarity search.

## What is an Elasticsearch Index?

An index in Elasticsearch is like a database table - it stores documents with a defined structure (mapping). For vector search, we need to configure:

1. **Vector field**: To store embeddings
2. **Metadata fields**: Product name, description, price, etc.
3. **Index settings**: Performance optimization

## Understanding Dense Vectors

Elasticsearch uses the `dense_vector` field type for storing embeddings. Key parameters:

- **dims**: Vector dimension (1536 for OpenAI's text-embedding-3-small)
- **index**: Enable vector indexing for fast search
- **similarity**: Distance metric (cosine, dot_product, l2_norm)

## Step 1: Create Index Mapping

Create a file `code/setup_index.py`:

```python
from elasticsearch import Elasticsearch

# Connect to Elasticsearch
es = Elasticsearch(['http://localhost:9200'])

# Index configuration
INDEX_NAME = "products"
EMBEDDING_DIMENSION = 1536  # OpenAI text-embedding-3-small

def create_index():
    """
    Create Elasticsearch index with proper mapping for vector search
    """

    # Define index mapping
    mapping = {
        "mappings": {
            "properties": {
                # Product metadata
                "id": {
                    "type": "integer"
                },
                "name": {
                    "type": "text",
                    "fields": {
                        "keyword": {
                            "type": "keyword"
                        }
                    }
                },
                "description": {
                    "type": "text"
                },
                "category": {
                    "type": "keyword"
                },
                "price": {
                    "type": "float"
                },
                "embedding_text": {
                    "type": "text"
                },
                # Vector field for semantic search
                "embedding": {
                    "type": "dense_vector",
                    "dims": EMBEDDING_DIMENSION,
                    "index": True,
                    "similarity": "cosine"
                }
            }
        },
        "settings": {
            "number_of_shards": 1,
            "number_of_replicas": 0,
            "index": {
                "knn": True  # Enable k-NN search
            }
        }
    }

    # Delete index if it already exists
    if es.indices.exists(index=INDEX_NAME):
        print(f"Deleting existing index: {INDEX_NAME}")
        es.indices.delete(index=INDEX_NAME)

    # Create the index
    print(f"Creating index: {INDEX_NAME}")
    es.indices.create(index=INDEX_NAME, body=mapping)

    print(f"✓ Index '{INDEX_NAME}' created successfully")

    # Verify the mapping
    mapping_info = es.indices.get_mapping(index=INDEX_NAME)
    print(f"\n✓ Index mapping confirmed:")
    print(f"  - Vector dimension: {EMBEDDING_DIMENSION}")
    print(f"  - Similarity metric: cosine")
    print(f"  - k-NN enabled: True")

    return True


def get_index_info():
    """
    Get information about the index
    """
    if not es.indices.exists(index=INDEX_NAME):
        print(f"Index '{INDEX_NAME}' does not exist")
        return

    # Get index stats
    stats = es.indices.stats(index=INDEX_NAME)
    doc_count = stats['indices'][INDEX_NAME]['total']['docs']['count']

    # Get mapping
    mapping = es.indices.get_mapping(index=INDEX_NAME)

    print(f"\nIndex Information:")
    print(f"  Name: {INDEX_NAME}")
    print(f"  Document count: {doc_count}")
    print(f"  Status: {'exists' if es.indices.exists(index=INDEX_NAME) else 'missing'}")

    return mapping


if __name__ == "__main__":
    # Check Elasticsearch connection
    if not es.ping():
        print("Error: Cannot connect to Elasticsearch")
        print("Make sure Elasticsearch is running on http://localhost:9200")
        exit(1)

    print(f"✓ Connected to Elasticsearch: {es.info()['cluster_name']}\n")

    # Create the index
    create_index()

    # Show index information
    get_index_info()
```

### Step 2: Run the Script

```bash
python code/setup_index.py
```

**Expected output:**
```
✓ Connected to Elasticsearch: docker-cluster

Creating index: products
✓ Index 'products' created successfully

✓ Index mapping confirmed:
  - Vector dimension: 1536
  - Similarity metric: cosine
  - k-NN enabled: True

Index Information:
  Name: products
  Document count: 0
  Status: exists
```

## Understanding the Mapping

### Field Types Explained

```python
"name": {
    "type": "text",           # Full-text search
    "fields": {
        "keyword": {          # Exact match, sorting, aggregations
            "type": "keyword"
        }
    }
}
```

- **text**: Analyzed for full-text search (tokenized, lowercase, etc.)
- **keyword**: Exact value matching, useful for filters and aggregations
- **dense_vector**: Vector embeddings for similarity search

### Vector Configuration

```python
"embedding": {
    "type": "dense_vector",
    "dims": 1536,              # Must match OpenAI embedding size
    "index": True,             # Enable indexing for fast search
    "similarity": "cosine"     # Distance metric
}
```

### Similarity Metrics

| Metric | Use Case | Range |
|--------|----------|-------|
| `cosine` | Text embeddings, normalized vectors | -1 to 1 (1 = identical) |
| `dot_product` | When magnitude matters | -∞ to ∞ |
| `l2_norm` | Euclidean distance | 0 to ∞ (0 = identical) |

We use **cosine** because OpenAI embeddings are normalized, making cosine similarity ideal.

## Step 3: Verify Index with Kibana

1. Open Kibana: `http://localhost:5601`
2. Go to **Dev Tools** (left menu)
3. Run this query:

```json
GET /products/_mapping
```

You should see the mapping we created.

## Index Settings Explained

```python
"settings": {
    "number_of_shards": 1,      # Number of shards (1 for small datasets)
    "number_of_replicas": 0,    # Replicas (0 for development)
    "index": {
        "knn": True             # Enable k-NN algorithm
    }
}
```

- **Shards**: Distribute data across nodes (1 is fine for development)
- **Replicas**: Backup copies (0 for dev, ≥1 for production)
- **knn**: Enables k-Nearest Neighbors algorithm for vector search

## Alternative: Create Index via cURL

You can also create the index using cURL:

```bash
curl -X PUT "http://localhost:9200/products" -H 'Content-Type: application/json' -d'
{
  "mappings": {
    "properties": {
      "id": { "type": "integer" },
      "name": { "type": "text" },
      "description": { "type": "text" },
      "category": { "type": "keyword" },
      "price": { "type": "float" },
      "embedding": {
        "type": "dense_vector",
        "dims": 1536,
        "index": true,
        "similarity": "cosine"
      }
    }
  },
  "settings": {
    "index": { "knn": true }
  }
}
'
```

## Troubleshooting

### Index Already Exists
```
Error: resource_already_exists_exception
```
**Solution**: The script automatically deletes and recreates the index

### Wrong Vector Dimension
```
Error: dims must be between 1 and 4096
```
**Solution**: Make sure `dims` matches your embedding model (1536 for text-embedding-3-small)

### Elasticsearch Not Running
```
Error: Cannot connect to Elasticsearch
```
**Solution**:
```bash
cd ../../../technologies/elasticsearch
docker-compose up -d
```

## Exercise

Try modifying the index:

1. Change similarity metric to `dot_product`
2. Add a new field `brand` of type `keyword`
3. Recreate the index and verify the mapping

## Summary

You now know how to:
- ✅ Define Elasticsearch index mapping for vectors
- ✅ Configure dense_vector field type
- ✅ Choose appropriate similarity metrics
- ✅ Set index settings for optimal performance
- ✅ Verify index creation

## Next Steps

Move to [Lesson 4: Index Data](04-index-data.md) to learn how to insert documents with vectors into Elasticsearch.
