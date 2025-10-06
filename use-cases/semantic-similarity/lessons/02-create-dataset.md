# Lesson 2: Create Dataset with Vectors

In this lesson, you'll learn how to create text embeddings using OpenAI's API and prepare data for indexing in Elasticsearch.

## What are Embeddings?

Embeddings are numerical representations of text. Similar texts have similar vector representations, allowing us to measure semantic similarity mathematically.

For example:
- "dog" → [0.23, -0.45, 0.67, ...]
- "puppy" → [0.25, -0.43, 0.65, ...] (similar values!)
- "computer" → [-0.89, 0.12, -0.34, ...] (different values)

## Sample Dataset

We'll create a simple dataset of product descriptions to demonstrate semantic search.

### Step 1: Create Sample Data

Create a file `code/sample_data.py`:

```python
"""
Sample product dataset for semantic similarity search
"""

PRODUCTS = [
    {
        "id": 1,
        "name": "Wireless Bluetooth Headphones",
        "description": "High-quality wireless headphones with noise cancellation and 30-hour battery life",
        "category": "Electronics",
        "price": 99.99
    },
    {
        "id": 2,
        "name": "Running Shoes",
        "description": "Lightweight athletic shoes perfect for running and jogging with excellent cushioning",
        "category": "Sports",
        "price": 79.99
    },
    {
        "id": 3,
        "name": "Laptop Stand",
        "description": "Adjustable aluminum laptop stand for better ergonomics and improved posture",
        "category": "Office",
        "price": 49.99
    },
    {
        "id": 4,
        "name": "Smart Watch",
        "description": "Fitness tracker smartwatch with heart rate monitor and GPS tracking",
        "category": "Electronics",
        "price": 199.99
    },
    {
        "id": 5,
        "name": "Yoga Mat",
        "description": "Non-slip exercise mat ideal for yoga, pilates, and floor exercises",
        "category": "Sports",
        "price": 29.99
    },
    {
        "id": 6,
        "name": "Coffee Maker",
        "description": "Programmable coffee machine with thermal carafe and auto-brew feature",
        "category": "Kitchen",
        "price": 89.99
    },
    {
        "id": 7,
        "name": "Desk Lamp",
        "description": "LED desk lamp with adjustable brightness and color temperature settings",
        "category": "Office",
        "price": 39.99
    },
    {
        "id": 8,
        "name": "Wireless Mouse",
        "description": "Ergonomic wireless mouse with precision tracking and long battery life",
        "category": "Electronics",
        "price": 34.99
    },
    {
        "id": 9,
        "name": "Water Bottle",
        "description": "Insulated stainless steel water bottle keeps drinks cold for 24 hours",
        "category": "Sports",
        "price": 24.99
    },
    {
        "id": 10,
        "name": "Notebook Set",
        "description": "Pack of 3 lined notebooks perfect for note-taking and journaling",
        "category": "Office",
        "price": 14.99
    }
]
```

### Step 2: Create Vector Generation Script

Create a file `code/create_vectors.py`:

```python
import os
from dotenv import load_dotenv
from openai import OpenAI
from sample_data import PRODUCTS
import json

# Load environment variables
load_dotenv()

# Initialize OpenAI client
client = OpenAI(api_key=os.getenv('OPENAI_API_KEY'))

def generate_embedding(text: str, model: str = "text-embedding-3-small") -> list:
    """
    Generate embedding vector for given text using OpenAI API

    Args:
        text: Input text to generate embedding for
        model: OpenAI embedding model to use

    Returns:
        List of floats representing the embedding vector
    """
    response = client.embeddings.create(
        input=text,
        model=model
    )
    return response.data[0].embedding


def create_dataset_with_vectors():
    """
    Create dataset with embeddings for each product
    """
    products_with_vectors = []

    print("Generating embeddings for products...")

    for product in PRODUCTS:
        # Combine name and description for richer embeddings
        text_to_embed = f"{product['name']}. {product['description']}"

        # Generate embedding
        embedding = generate_embedding(text_to_embed)

        # Add embedding to product data
        product_with_vector = {
            **product,
            "embedding": embedding,
            "embedding_text": text_to_embed  # Store what we embedded
        }

        products_with_vectors.append(product_with_vector)
        print(f"✓ Generated embedding for: {product['name']}")

    # Save to file for later use
    with open('data/products_with_vectors.json', 'w') as f:
        json.dump(products_with_vectors, f, indent=2)

    print(f"\n✓ Successfully created {len(products_with_vectors)} product embeddings")
    print(f"✓ Saved to: data/products_with_vectors.json")
    print(f"✓ Embedding dimension: {len(products_with_vectors[0]['embedding'])}")

    return products_with_vectors


if __name__ == "__main__":
    # Create data directory if it doesn't exist
    os.makedirs('data', exist_ok=True)

    # Generate dataset with vectors
    dataset = create_dataset_with_vectors()

    # Show sample embedding
    sample = dataset[0]
    print(f"\nSample product: {sample['name']}")
    print(f"Embedding preview (first 5 values): {sample['embedding'][:5]}")
```

### Step 3: Run the Script

```bash
python code/create_vectors.py
```

**Expected output:**
```
Generating embeddings for products...
✓ Generated embedding for: Wireless Bluetooth Headphones
✓ Generated embedding for: Running Shoes
✓ Generated embedding for: Laptop Stand
...
✓ Successfully created 10 product embeddings
✓ Saved to: data/products_with_vectors.json
✓ Embedding dimension: 1536

Sample product: Wireless Bluetooth Headphones
Embedding preview (first 5 values): [0.0234, -0.0456, 0.0789, -0.0123, 0.0567]
```

## Understanding the Code

### Key Concepts

1. **Text Preparation**: We combine product name and description to create richer embeddings
2. **API Call**: OpenAI's `embeddings.create()` generates the vector
3. **Dimension**: `text-embedding-3-small` produces 1536-dimensional vectors
4. **Storage**: We save the vectors to JSON for reuse

### Why Combine Name and Description?

```python
text_to_embed = f"{product['name']}. {product['description']}"
```

This gives the model more context, resulting in better semantic representations.

## Batch Processing (Optional)

For larger datasets, you can process multiple texts in one API call:

```python
def generate_embeddings_batch(texts: list, model: str = "text-embedding-3-small") -> list:
    """Generate embeddings for multiple texts at once"""
    response = client.embeddings.create(
        input=texts,  # Pass list of texts
        model=model
    )
    return [item.embedding for item in response.data]

# Usage
texts = [f"{p['name']}. {p['description']}" for p in PRODUCTS]
embeddings = generate_embeddings_batch(texts)
```

## Cost Estimation

OpenAI charges per token:
- **Model**: text-embedding-3-small
- **Cost**: $0.02 per 1M tokens
- **Our dataset**: ~500 tokens
- **Estimated cost**: ~$0.00001 (negligible)

For production with 100K products:
- Estimated tokens: ~5M
- Estimated cost: ~$0.10

## Exercise

Try modifying the dataset:

1. Add 5 more products to `sample_data.py`
2. Run the script again
3. Observe how embeddings change

## Troubleshooting

### API Key Error
```
Error: Incorrect API key provided
```
**Solution**: Check your `.env` file has the correct `OPENAI_API_KEY`

### Rate Limit Error
```
Error: Rate limit exceeded
```
**Solution**: Add delay between requests or upgrade your OpenAI plan

### Module Not Found
```
Error: No module named 'openai'
```
**Solution**: Make sure virtual environment is activated and run `pip install openai`

## Summary

You now know how to:
- ✅ Prepare text data for embedding generation
- ✅ Use OpenAI API to generate embeddings
- ✅ Store embeddings with product data
- ✅ Understand embedding dimensions and costs

## Next Steps

Move to [Lesson 3: Prepare Elasticsearch Index](03-prepare-index.md) to learn how to configure Elasticsearch for vector search.
