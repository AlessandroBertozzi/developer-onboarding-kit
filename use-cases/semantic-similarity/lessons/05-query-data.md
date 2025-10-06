# Lesson 5: Query Data

In this lesson, you'll learn how to perform semantic similarity searches using Elasticsearch's k-NN (k-Nearest Neighbors) search.

## What is k-NN Search?

k-NN search finds the k most similar vectors to a query vector. For example:
- Query: "wireless earbuds"
- Results: Products semantically similar to wireless earbuds

## Search Process

1. Convert query text to embedding vector (using OpenAI)
2. Search Elasticsearch for similar vectors
3. Return most relevant results

## Step 1: Create Search Script

Create a file `code/search.py`:

```python
import os
from dotenv import load_dotenv
from elasticsearch import Elasticsearch
from openai import OpenAI

# Load environment variables
load_dotenv()

# Initialize clients
es = Elasticsearch(['http://localhost:9200'])
openai_client = OpenAI(api_key=os.getenv('OPENAI_API_KEY'))

INDEX_NAME = "products"

def generate_query_embedding(query_text: str) -> list:
    """
    Generate embedding for search query using OpenAI
    """
    response = openai_client.embeddings.create(
        input=query_text,
        model="text-embedding-3-small"
    )
    return response.data[0].embedding


def search_products(query: str, k: int = 5):
    """
    Search for products using semantic similarity

    Args:
        query: Search query text
        k: Number of results to return (default: 5)

    Returns:
        List of matching products with scores
    """
    print(f"\nSearching for: '{query}'")
    print(f"{'='*60}")

    # Generate embedding for query
    query_embedding = generate_query_embedding(query)

    # Perform k-NN search
    response = es.search(
        index=INDEX_NAME,
        body={
            "size": k,
            "query": {
                "knn": {
                    "field": "embedding",
                    "query_vector": query_embedding,
                    "k": k,
                    "num_candidates": 100  # Number of candidates to consider
                }
            },
            "_source": ["id", "name", "description", "category", "price"]
        }
    )

    # Process results
    results = []
    for i, hit in enumerate(response['hits']['hits']):
        result = {
            "rank": i + 1,
            "score": hit['_score'],
            "product": hit['_source']
        }
        results.append(result)

        # Print result
        product = hit['_source']
        print(f"\n{i+1}. {product['name']}")
        print(f"   Score: {hit['_score']:.4f}")
        print(f"   Category: {product['category']}")
        print(f"   Price: ${product['price']}")
        print(f"   Description: {product['description']}")

    print(f"\n{'='*60}")
    return results


def search_with_filters(query: str, category: str = None, max_price: float = None, k: int = 5):
    """
    Search with additional filters

    Args:
        query: Search query text
        category: Filter by category (optional)
        max_price: Filter by maximum price (optional)
        k: Number of results to return
    """
    print(f"\nSearching for: '{query}'")
    if category:
        print(f"Category filter: {category}")
    if max_price:
        print(f"Max price: ${max_price}")
    print(f"{'='*60}")

    # Generate embedding for query
    query_embedding = generate_query_embedding(query)

    # Build filter conditions
    filters = []
    if category:
        filters.append({"term": {"category": category}})
    if max_price:
        filters.append({"range": {"price": {"lte": max_price}}})

    # Build query with filters
    search_body = {
        "size": k,
        "query": {
            "bool": {
                "must": [
                    {
                        "knn": {
                            "field": "embedding",
                            "query_vector": query_embedding,
                            "k": k,
                            "num_candidates": 100
                        }
                    }
                ],
                "filter": filters
            }
        },
        "_source": ["id", "name", "description", "category", "price"]
    }

    # Perform search
    response = es.search(index=INDEX_NAME, body=search_body)

    # Process results
    results = []
    for i, hit in enumerate(response['hits']['hits']):
        product = hit['_source']
        results.append({
            "rank": i + 1,
            "score": hit['_score'],
            "product": product
        })

        print(f"\n{i+1}. {product['name']}")
        print(f"   Score: {hit['_score']:.4f}")
        print(f"   Category: {product['category']}")
        print(f"   Price: ${product['price']}")
        print(f"   Description: {product['description']}")

    print(f"\n{'='*60}")
    return results


def compare_queries(query1: str, query2: str, k: int = 3):
    """
    Compare results from two different queries
    """
    print(f"\n{'='*60}")
    print(f"COMPARING QUERIES")
    print(f"{'='*60}")

    print(f"\nQuery 1: '{query1}'")
    results1 = search_products(query1, k)

    print(f"\n\nQuery 2: '{query2}'")
    results2 = search_products(query2, k)

    return results1, results2


if __name__ == "__main__":
    # Check connections
    if not es.ping():
        print("Error: Cannot connect to Elasticsearch")
        exit(1)

    if not es.indices.exists(index=INDEX_NAME):
        print(f"Error: Index '{INDEX_NAME}' does not exist")
        exit(1)

    print(f"✓ Connected to Elasticsearch")
    print(f"✓ Index '{INDEX_NAME}' ready")

    # Example 1: Basic semantic search
    print("\n" + "="*60)
    print("EXAMPLE 1: Basic Semantic Search")
    print("="*60)
    search_products("wireless audio devices", k=3)

    # Example 2: Search with filters
    print("\n\n" + "="*60)
    print("EXAMPLE 2: Search with Filters")
    print("="*60)
    search_with_filters("fitness equipment", category="Sports", max_price=50, k=3)

    # Example 3: Compare similar queries
    print("\n\n" + "="*60)
    print("EXAMPLE 3: Compare Semantic Similarity")
    print("="*60)
    compare_queries("gadgets for work", "office equipment", k=3)

    # Example 4: Interactive search
    print("\n\n" + "="*60)
    print("EXAMPLE 4: Interactive Search")
    print("="*60)
    while True:
        query = input("\nEnter search query (or 'quit' to exit): ")
        if query.lower() == 'quit':
            break
        search_products(query, k=5)
```

## Step 2: Run Search Examples

```bash
python code/search.py
```

**Expected output:**
```
✓ Connected to Elasticsearch
✓ Index 'products' ready

============================================================
EXAMPLE 1: Basic Semantic Search
============================================================

Searching for: 'wireless audio devices'
============================================================

1. Wireless Bluetooth Headphones
   Score: 0.8934
   Category: Electronics
   Price: $99.99
   Description: High-quality wireless headphones with noise cancellation...

2. Smart Watch
   Score: 0.7521
   Category: Electronics
   Price: $199.99
   Description: Fitness tracker smartwatch with heart rate monitor...

3. Wireless Mouse
   Score: 0.7234
   Category: Electronics
   Price: $34.99
   Description: Ergonomic wireless mouse with precision tracking...
```

## Understanding k-NN Query

### Basic k-NN Query Structure

```python
{
    "query": {
        "knn": {
            "field": "embedding",           # Vector field to search
            "query_vector": [0.1, 0.2, ...], # Query embedding
            "k": 5,                          # Number of results
            "num_candidates": 100            # Candidates to consider
        }
    }
}
```

### Parameters Explained

- **field**: The dense_vector field containing embeddings
- **query_vector**: The embedding of your search query
- **k**: Number of nearest neighbors to return
- **num_candidates**: Number of documents to consider (higher = more accurate but slower)

### Choosing num_candidates

| Dataset Size | Recommended num_candidates |
|--------------|---------------------------|
| < 1,000 | k * 10 |
| 1,000 - 10,000 | k * 20 |
| > 10,000 | k * 50 |

## Search with Filters

Combine semantic search with traditional filters:

```python
{
    "query": {
        "bool": {
            "must": [
                {
                    "knn": {
                        "field": "embedding",
                        "query_vector": [...],
                        "k": 5
                    }
                }
            ],
            "filter": [
                {"term": {"category": "Electronics"}},
                {"range": {"price": {"lte": 100}}}
            ]
        }
    }
}
```

This finds products that:
1. Are semantically similar to the query
2. Match the category "Electronics"
3. Have price ≤ $100

## Understanding Scores

The score represents similarity:
- **Higher score** = more similar
- **Cosine similarity range**: -1 to 1 (we use 0 to 1 for normalized vectors)
- **Typical scores**: 0.6-0.9 for good matches

## Step 3: Test Different Queries

Try these queries to see semantic search in action:

```python
# These should return similar results (semantic similarity)
search_products("headphones for music")      # → Wireless Bluetooth Headphones
search_products("audio equipment wireless")   # → Wireless Bluetooth Headphones
search_products("earphones bluetooth")        # → Wireless Bluetooth Headphones

# Exercise equipment
search_products("workout gear")               # → Yoga Mat, Running Shoes
search_products("fitness accessories")        # → Smart Watch, Yoga Mat

# Work-related items
search_products("office supplies")            # → Notebook Set, Desk Lamp
search_products("desk accessories")           # → Laptop Stand, Desk Lamp
```

## Advanced: Hybrid Search

Combine semantic search with keyword search:

```python
def hybrid_search(query: str, k: int = 5):
    """
    Combine k-NN (semantic) with keyword search
    """
    query_embedding = generate_query_embedding(query)

    response = es.search(
        index=INDEX_NAME,
        body={
            "size": k,
            "query": {
                "bool": {
                    "should": [
                        # Semantic search (70% weight)
                        {
                            "knn": {
                                "field": "embedding",
                                "query_vector": query_embedding,
                                "k": k,
                                "num_candidates": 100,
                                "boost": 0.7
                            }
                        },
                        # Keyword search (30% weight)
                        {
                            "multi_match": {
                                "query": query,
                                "fields": ["name^2", "description"],
                                "boost": 0.3
                            }
                        }
                    ]
                }
            }
        }
    )

    return response['hits']['hits']
```

## Visualization with Kibana

1. Open Kibana: `http://localhost:5601`
2. Go to **Dev Tools**
3. Test k-NN search:

```json
POST /products/_search
{
  "query": {
    "knn": {
      "field": "embedding",
      "query_vector": [0.1, 0.2, ...],  # Paste actual embedding here
      "k": 3,
      "num_candidates": 50
    }
  }
}
```

## Performance Tips

1. **Increase num_candidates** for better accuracy (slower)
2. **Use filters** to reduce search space
3. **Cache frequent queries** to avoid re-generating embeddings
4. **Batch queries** when searching multiple times

## Exercise

1. **Create a recommendation function**: Given a product ID, find similar products
2. **Add price range filter**: Search within specific price ranges
3. **Category-based search**: Search only within specific categories

## Troubleshooting

### No Results Returned
```python
# Check if documents are indexed
es.count(index=INDEX_NAME)
```

### Low Similarity Scores
- Query might be too generic
- Try more specific queries
- Check if embeddings were generated correctly

### Dimension Mismatch Error
- Ensure query embedding has same dimensions as indexed vectors (1536)

## Summary

You now know how to:
- ✅ Perform k-NN vector similarity search
- ✅ Generate query embeddings with OpenAI
- ✅ Combine semantic search with filters
- ✅ Interpret similarity scores
- ✅ Optimize search performance
- ✅ Build hybrid search combining semantic and keyword search

## Congratulations! 🎉

You've completed the Semantic Similarity use case! You now understand:
- Vector embeddings and their generation
- Elasticsearch configuration for vector search
- Indexing and querying vector data
- Building production-ready semantic search

## Next Steps

- Explore other use cases in the `use-cases/` folder
- Try using Qdrant vector database (see `technologies/qdrant`)
- Build a web interface for your search application
- Experiment with different embedding models
