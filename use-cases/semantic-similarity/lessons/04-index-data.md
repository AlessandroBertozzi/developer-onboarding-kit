# Lesson 4: Index Data

In this lesson, you'll learn how to insert documents with vector embeddings into Elasticsearch.

## What is Indexing?

Indexing is the process of adding documents to Elasticsearch. For semantic search, each document contains:
- Metadata (product info)
- Vector embedding (for similarity search)

## Indexing Methods

Elasticsearch offers two main methods:
1. **Single document**: Index one document at a time
2. **Bulk indexing**: Index multiple documents in one request (faster)

We'll use bulk indexing for better performance.

## Step 1: Load Dataset with Vectors

First, we need to load the vectors we created in Lesson 2.

Create a file `code/index_data.py`:

```python
import json
from elasticsearch import Elasticsearch
from elasticsearch.helpers import bulk

# Connect to Elasticsearch
es = Elasticsearch(['http://localhost:9200'])

INDEX_NAME = "products"

def load_products_with_vectors():
    """
    Load products with vectors from JSON file
    """
    with open('data/products_with_vectors.json', 'r') as f:
        products = json.load(f)

    print(f"✓ Loaded {len(products)} products from file")
    return products


def index_products_single(products):
    """
    Index products one by one (slower method)
    """
    print("\nIndexing products individually...")

    for product in products:
        es.index(
            index=INDEX_NAME,
            id=product['id'],  # Use product ID as document ID
            document=product
        )
        print(f"  ✓ Indexed: {product['name']}")

    # Refresh index to make documents searchable immediately
    es.indices.refresh(index=INDEX_NAME)

    print(f"✓ Successfully indexed {len(products)} products")


def index_products_bulk(products):
    """
    Index products using bulk API (faster method)
    """
    print("\nIndexing products using bulk API...")

    # Prepare bulk actions
    actions = []
    for product in products:
        action = {
            "_index": INDEX_NAME,
            "_id": product['id'],
            "_source": product
        }
        actions.append(action)

    # Execute bulk indexing
    success, failed = bulk(es, actions, raise_on_error=False)

    print(f"✓ Successfully indexed: {success} documents")
    if failed:
        print(f"✗ Failed to index: {len(failed)} documents")

    # Refresh index
    es.indices.refresh(index=INDEX_NAME)

    return success, failed


def verify_indexing():
    """
    Verify that documents were indexed correctly
    """
    # Get index statistics
    stats = es.indices.stats(index=INDEX_NAME)
    doc_count = stats['indices'][INDEX_NAME]['total']['docs']['count']

    print(f"\n{'='*50}")
    print(f"Index Verification")
    print(f"{'='*50}")
    print(f"Index name: {INDEX_NAME}")
    print(f"Total documents: {doc_count}")

    # Get a sample document
    if doc_count > 0:
        result = es.get(index=INDEX_NAME, id=1)
        sample_doc = result['_source']

        print(f"\nSample document (ID: 1):")
        print(f"  Name: {sample_doc['name']}")
        print(f"  Description: {sample_doc['description']}")
        print(f"  Category: {sample_doc['category']}")
        print(f"  Price: ${sample_doc['price']}")
        print(f"  Embedding dimension: {len(sample_doc['embedding'])}")
        print(f"  Embedding preview: {sample_doc['embedding'][:5]}...")

    return doc_count


def delete_all_documents():
    """
    Delete all documents from the index (useful for re-indexing)
    """
    print(f"\nDeleting all documents from index: {INDEX_NAME}")

    es.delete_by_query(
        index=INDEX_NAME,
        body={"query": {"match_all": {}}}
    )

    es.indices.refresh(index=INDEX_NAME)
    print(f"✓ All documents deleted")


if __name__ == "__main__":
    # Check Elasticsearch connection
    if not es.ping():
        print("Error: Cannot connect to Elasticsearch")
        exit(1)

    # Check if index exists
    if not es.indices.exists(index=INDEX_NAME):
        print(f"Error: Index '{INDEX_NAME}' does not exist")
        print("Please run setup_index.py first")
        exit(1)

    print(f"✓ Connected to Elasticsearch")
    print(f"✓ Index '{INDEX_NAME}' exists")

    # Load products with vectors
    products = load_products_with_vectors()

    # Method 1: Index one by one (uncomment to use)
    # index_products_single(products)

    # Method 2: Bulk indexing (recommended)
    success, failed = index_products_bulk(products)

    # Verify indexing
    verify_indexing()
```

## Step 2: Run the Indexing Script

Make sure you have:
1. ✅ Created vectors (Lesson 2)
2. ✅ Created index (Lesson 3)
3. ✅ Elasticsearch running

Then run:

```bash
python code/index_data.py
```

**Expected output:**
```
✓ Connected to Elasticsearch
✓ Index 'products' exists
✓ Loaded 10 products from file

Indexing products using bulk API...
✓ Successfully indexed: 10 documents

==================================================
Index Verification
==================================================
Index name: products
Total documents: 10

Sample document (ID: 1):
  Name: Wireless Bluetooth Headphones
  Description: High-quality wireless headphones with noise cancellation and 30-hour battery life
  Category: Electronics
  Price: $99.99
  Embedding dimension: 1536
  Embedding preview: [0.0234, -0.0456, 0.0789, -0.0123, 0.0567]...
```

## Understanding Bulk Indexing

### Single Document Indexing

```python
es.index(
    index=INDEX_NAME,
    id=product['id'],
    document=product
)
```

- **Pros**: Simple, easy to understand
- **Cons**: Slow for large datasets (one HTTP request per document)

### Bulk Indexing

```python
from elasticsearch.helpers import bulk

actions = [
    {
        "_index": INDEX_NAME,
        "_id": product['id'],
        "_source": product
    }
    for product in products
]

bulk(es, actions)
```

- **Pros**: Much faster (one HTTP request for all documents)
- **Cons**: Slightly more complex

### Performance Comparison

| Method | 10 docs | 100 docs | 1000 docs |
|--------|---------|----------|-----------|
| Single | ~1 sec | ~10 sec | ~100 sec |
| Bulk | ~0.1 sec | ~0.5 sec | ~3 sec |

## Step 3: Verify with Kibana

1. Open Kibana: `http://localhost:5601`
2. Go to **Dev Tools**
3. Run these queries:

**Count documents:**
```json
GET /products/_count
```

**Get a specific document:**
```json
GET /products/_doc/1
```

**Search all products:**
```json
GET /products/_search
{
  "query": {
    "match_all": {}
  }
}
```

## Understanding Document ID

```python
"_id": product['id']
```

- Elasticsearch document ID (unique identifier)
- Using product ID makes it easy to update/delete specific products
- If not provided, Elasticsearch generates a random ID

## Refresh Index

```python
es.indices.refresh(index=INDEX_NAME)
```

By default, Elasticsearch has a 1-second refresh interval. Calling `refresh()` makes documents immediately searchable.

## Update vs Insert

To update a document:

```python
# Full document replacement
es.index(index=INDEX_NAME, id=1, document=updated_product)

# Partial update
es.update(
    index=INDEX_NAME,
    id=1,
    body={
        "doc": {
            "price": 89.99  # Update only price
        }
    }
)
```

## Delete Documents

```python
# Delete single document
es.delete(index=INDEX_NAME, id=1)

# Delete by query
es.delete_by_query(
    index=INDEX_NAME,
    body={
        "query": {
            "match": {
                "category": "Electronics"
            }
        }
    }
)
```

## Error Handling

Add error handling for production:

```python
from elasticsearch import ElasticsearchException

try:
    success, failed = bulk(es, actions, raise_on_error=False)

    if failed:
        for item in failed:
            print(f"Failed to index document: {item}")

except ElasticsearchException as e:
    print(f"Elasticsearch error: {e}")
```

## Exercise

Try these tasks:

1. **Add a new product** to `sample_data.py`
2. **Regenerate vectors** (run `create_vectors.py`)
3. **Re-index data** (run `index_data.py`)
4. **Verify** the new product is indexed

## Troubleshooting

### File Not Found
```
Error: [Errno 2] No such file or directory: 'data/products_with_vectors.json'
```
**Solution**: Run `python code/create_vectors.py` first

### Index Not Found
```
Error: Index 'products' does not exist
```
**Solution**: Run `python code/setup_index.py` first

### Dimension Mismatch
```
Error: field [embedding] has different dimensions
```
**Solution**: Make sure index mapping dims matches embedding dimension (1536)

## Summary

You now know how to:
- ✅ Index documents with vectors in Elasticsearch
- ✅ Use bulk API for efficient indexing
- ✅ Verify indexed documents
- ✅ Update and delete documents
- ✅ Handle indexing errors

## Next Steps

Move to [Lesson 5: Query Data](05-query-data.md) to learn how to perform semantic similarity searches.
