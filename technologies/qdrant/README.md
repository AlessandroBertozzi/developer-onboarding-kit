# Qdrant

Qdrant is an open-source vector database optimized for semantic similarity search and high-dimensional vector matching. It's particularly useful for AI applications, machine learning, and semantic search.

## Key Features

- **Vector Search**: Efficient search on high-dimensional vectors
- **Filters**: Support for complex filters combined with vector search
- **Scalability**: Distributed architecture with sharding and replication
- **Performance**: Optimized for low latency and high throughput
- **RESTful & gRPC API**: Multiple interfaces for integration
- **Payload Storage**: Store metadata alongside vectors

## Use Cases

- **Semantic Search**: Search by semantic similarity
- **Recommendation Systems**: Build recommendation engines
- **Image Search**: Find similar images
- **Document Similarity**: Find related documents
- **Anomaly Detection**: Detect anomalies in data
- **RAG (Retrieval Augmented Generation)**: For LLMs and chatbots

## Quick Start with Docker

### Prerequisites

- Docker and Docker Compose installed (see [technologies/docker](../docker/README.md))

### Start

```bash
docker-compose up -d
```

This will start:
- Qdrant at `http://localhost:6333`
- Web Dashboard UI at `http://localhost:6333/dashboard`

### Verify

```bash
# Check that Qdrant is running
curl http://localhost:6333

# Or open browser to dashboard
open http://localhost:6333/dashboard
```

### Stop

```bash
docker-compose down
```

### Remove data

```bash
docker-compose down -v
```

## API Basics

### Create a Collection

```bash
curl -X PUT "http://localhost:6333/collections/my_collection" \
  -H 'Content-Type: application/json' \
  -d '{
    "vectors": {
      "size": 384,
      "distance": "Cosine"
    }
  }'
```

### Insert Vectors

```bash
curl -X PUT "http://localhost:6333/collections/my_collection/points" \
  -H 'Content-Type: application/json' \
  -d '{
    "points": [
      {
        "id": 1,
        "vector": [0.1, 0.2, 0.3, ...],
        "payload": {
          "title": "Document 1",
          "category": "tech"
        }
      }
    ]
  }'
```

### Search by Similarity

```bash
curl -X POST "http://localhost:6333/collections/my_collection/points/search" \
  -H 'Content-Type: application/json' \
  -d '{
    "vector": [0.1, 0.2, 0.3, ...],
    "limit": 10,
    "with_payload": true
  }'
```

### Search with Filters

```bash
curl -X POST "http://localhost:6333/collections/my_collection/points/search" \
  -H 'Content-Type: application/json' \
  -d '{
    "vector": [0.1, 0.2, 0.3, ...],
    "filter": {
      "must": [
        {
          "key": "category",
          "match": {
            "value": "tech"
          }
        }
      ]
    },
    "limit": 10
  }'
```

## Client Libraries

### Python

```bash
pip install qdrant-client
```

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct

# Connect
client = QdrantClient(host="localhost", port=6333)

# Create collection
client.create_collection(
    collection_name="my_collection",
    vectors_config=VectorParams(size=384, distance=Distance.COSINE)
)

# Insert points
client.upsert(
    collection_name="my_collection",
    points=[
        PointStruct(
            id=1,
            vector=[0.1, 0.2, 0.3, ...],
            payload={"title": "Document 1"}
        )
    ]
)

# Search
results = client.search(
    collection_name="my_collection",
    query_vector=[0.1, 0.2, 0.3, ...],
    limit=10
)
```

### JavaScript/TypeScript

```bash
npm install @qdrant/js-client-rest
```

```javascript
import { QdrantClient } from '@qdrant/js-client-rest';

const client = new QdrantClient({ host: 'localhost', port: 6333 });

// Create collection
await client.createCollection('my_collection', {
  vectors: { size: 384, distance: 'Cosine' }
});

// Insert points
await client.upsert('my_collection', {
  points: [
    {
      id: 1,
      vector: [0.1, 0.2, 0.3, ...],
      payload: { title: 'Document 1' }
    }
  ]
});

// Search
const results = await client.search('my_collection', {
  vector: [0.1, 0.2, 0.3, ...],
  limit: 10
});
```

## Dashboard

The Web UI is available at `http://localhost:6333/dashboard` and allows you to:

- View collections and statistics
- Explore points and their payloads
- Test search queries
- Monitor performance
- Manage collections

## Distance Metrics

Qdrant supports different distance metrics:

- **Cosine**: Cosine similarity (recommended for text embeddings)
- **Euclidean**: Euclidean distance
- **Dot**: Dot product

## Configuration

Qdrant configuration can be modified in the `docker-compose.yml` file:

- Ports: HTTP (6333), gRPC (6334)
- Volume: Data persistence
- Memory: Resources allocated to container

## Best Practices

1. **Vector Size**: Use appropriate embedding models (e.g., 384 for sentence-transformers)
2. **Batch Operations**: Insert points in batches for better performance
3. **Indexing**: Use HNSW index for fast searches on large datasets
4. **Filters**: Combine filters and vector search for more precise results
5. **Monitoring**: Monitor metrics and performance via dashboard
6. **Backup**: Make regular snapshots of collections

## Useful Resources

- [Official Documentation](https://qdrant.tech/documentation/)
- [API Reference](https://qdrant.github.io/qdrant/redoc/index.html)
- [Examples & Tutorials](https://qdrant.tech/documentation/tutorials/)
- [Python Client](https://github.com/qdrant/qdrant-client)
- [Semantic Search Tutorial](https://qdrant.tech/documentation/tutorials/search-beginners/)
- [Integration with LangChain](https://python.langchain.com/docs/integrations/vectorstores/qdrant)
