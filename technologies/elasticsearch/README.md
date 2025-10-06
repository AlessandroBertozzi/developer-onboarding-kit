# Elasticsearch

Elasticsearch is a distributed search and analytics engine built on Apache Lucene, designed for full-text search, log analysis, and real-time data visualization.

## Key Features

- **Full-text search**: Advanced text search with support for stemming, synonyms, fuzzy search
- **Scalability**: Distributed architecture that scales horizontally
- **Near real-time**: Near real-time indexing and search
- **RESTful API**: Simple HTTP/JSON interface
- **Analytics**: Complex aggregations and data analysis

## Quick Start with Docker

### Prerequisites

- Docker and Docker Compose installed (see [technologies/docker](../docker/README.md))

### Start

```bash
docker-compose up -d
```

This will start:
- Elasticsearch at `http://localhost:9200`
- Kibana (UI) at `http://localhost:5601`

### Verify

```bash
# Check that Elasticsearch is running
curl http://localhost:9200

# Or open browser
open http://localhost:9200
```

### Stop

```bash
docker-compose down
```

### Remove data

```bash
docker-compose down -v
```

## Basic Commands

### Create an index

```bash
curl -X PUT "localhost:9200/my-index"
```

### Index a document

```bash
curl -X POST "localhost:9200/my-index/_doc/1" -H 'Content-Type: application/json' -d'
{
  "title": "Elasticsearch Tutorial",
  "description": "Learning Elasticsearch",
  "tags": ["search", "database"]
}
'
```

### Search documents

```bash
curl -X GET "localhost:9200/my-index/_search?q=Elasticsearch"
```

### Search with query DSL

```bash
curl -X GET "localhost:9200/my-index/_search" -H 'Content-Type: application/json' -d'
{
  "query": {
    "match": {
      "title": "Elasticsearch"
    }
  }
}
'
```

## Kibana

Kibana is the web interface for visualizing and managing Elasticsearch.

Access at: `http://localhost:5601`

Features:
- **Dev Tools**: Console for testing Elasticsearch queries
- **Discover**: Explore your data
- **Visualize**: Create charts and visualizations
- **Dashboard**: Combine visualizations into dashboards

## Useful Resources

- [Official Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Elasticsearch Tutorial](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html)
- [Query DSL](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html)
- [Elasticsearch in Python](https://elasticsearch-py.readthedocs.io/)
- [Elasticsearch in JavaScript](https://www.elastic.co/guide/en/elasticsearch/client/javascript-api/current/index.html)

## Configuration

Elasticsearch configuration can be modified in the `docker-compose.yml` file:

- `ES_JAVA_OPTS`: JVM memory (default: -Xms512m -Xmx512m)
- `discovery.type`: Cluster mode (default: single-node for development)
- `xpack.security.enabled`: Security (disabled by default in dev)

## Best Practices

1. **Mappings**: Always define explicit mappings for your indices
2. **Bulk Operations**: Use bulk API to index many documents
3. **Aliases**: Use aliases to manage multiple versions of indices
4. **Monitoring**: Monitor cluster performance
5. **Backup**: Use snapshots for regular backups
