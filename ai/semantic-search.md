# Semantic Search

Semantic search uses vector embeddings and machine learning to understand the meaning and context of queries, enabling more intelligent search results beyond simple keyword matching.

## Table of Contents

- [Overview](#overview)
- [Vector-Based Similarity Search](#vector-based-similarity-search)
- [Embedding Models](#embedding-models)
- [Hybrid Search](#hybrid-search)
- [Performance Optimization](#performance-optimization)
- [Complete Implementation Examples](#complete-implementation-examples)
- [Best Practices](#best-practices)

## Overview

Traditional keyword search matches exact terms, while semantic search understands intent and meaning. For example, searching for "laptop overheating" will also find documents about "computer temperature issues" even without exact keyword matches.

### How It Works

1. **Text Encoding**: Convert documents and queries into high-dimensional vectors (embeddings)
2. **Similarity Computation**: Calculate vector similarity using cosine similarity or dot product
3. **Ranking**: Return most semantically similar results
4. **Hybrid Fusion**: Optionally combine with keyword scores for best results

## Vector-Based Similarity Search

### Vector Embeddings Explained

Embeddings are numerical representations of text in a high-dimensional space where semantically similar texts are positioned close together.

```python
# Example: Text to vector embedding
text = "artificial intelligence in healthcare"
embedding = [0.234, -0.567, 0.891, ...]  # 768-1536 dimensions typically
```

### Similarity Metrics

**Cosine Similarity** (most common):
```python
import numpy as np
from numpy.linalg import norm

def cosine_similarity(vec1, vec2):
    """Calculate cosine similarity between two vectors."""
    return np.dot(vec1, vec2) / (norm(vec1) * norm(vec2))

# Example
query_vec = np.array([0.2, 0.5, 0.8])
doc_vec = np.array([0.3, 0.4, 0.9])
similarity = cosine_similarity(query_vec, doc_vec)
print(f"Similarity: {similarity:.4f}")  # Output: 0.9926
```

**Dot Product** (faster, works well with normalized vectors):
```python
def dot_product_similarity(vec1, vec2):
    """Calculate dot product similarity."""
    return np.dot(vec1, vec2)
```

**Euclidean Distance** (less common for text):
```python
def euclidean_similarity(vec1, vec2):
    """Convert Euclidean distance to similarity score."""
    distance = np.linalg.norm(vec1 - vec2)
    return 1 / (1 + distance)
```

### Vector Search Implementation

```python
from typing import List, Tuple
import numpy as np

class VectorSearchEngine:
    """Simple in-memory vector search engine."""

    def __init__(self):
        self.documents = []
        self.embeddings = []
        self.metadata = []

    def add_document(self, doc_id: str, text: str, embedding: np.ndarray, metadata: dict = None):
        """Add a document to the search index."""
        self.documents.append({"id": doc_id, "text": text})
        self.embeddings.append(embedding)
        self.metadata.append(metadata or {})

    def search(self, query_embedding: np.ndarray, top_k: int = 10) -> List[Tuple[str, float]]:
        """Search for similar documents."""
        if not self.embeddings:
            return []

        # Calculate similarities for all documents
        embeddings_matrix = np.array(self.embeddings)
        similarities = np.dot(embeddings_matrix, query_embedding)

        # Get top-k results
        top_indices = np.argsort(similarities)[-top_k:][::-1]

        results = []
        for idx in top_indices:
            doc = self.documents[idx]
            score = similarities[idx]
            results.append({
                "id": doc["id"],
                "text": doc["text"],
                "score": float(score),
                "metadata": self.metadata[idx]
            })

        return results

# Usage example
engine = VectorSearchEngine()
engine.add_document("doc1", "Machine learning tutorial", np.random.rand(384))
engine.add_document("doc2", "Deep learning basics", np.random.rand(384))

query_vec = np.random.rand(384)
results = engine.search(query_vec, top_k=5)
```

## Embedding Models

### OpenAI Embeddings

OpenAI provides state-of-the-art embedding models optimized for semantic search.

```python
import openai
from openai import OpenAI

client = OpenAI(api_key="your-api-key")

def get_openai_embedding(text: str, model: str = "text-embedding-3-large") -> List[float]:
    """Generate embeddings using OpenAI API."""
    response = client.embeddings.create(
        model=model,
        input=text,
        encoding_format="float"
    )
    return response.data[0].embedding

# Example usage
text = "How to implement semantic search with AI"
embedding = get_openai_embedding(text)
print(f"Embedding dimension: {len(embedding)}")  # 3072 for text-embedding-3-large

# Batch processing for efficiency
texts = ["document 1", "document 2", "document 3"]
response = client.embeddings.create(
    model="text-embedding-3-small",  # 1536 dimensions, faster
    input=texts
)
embeddings = [item.embedding for item in response.data]
```

**OpenAI Model Comparison:**

| Model | Dimensions | Performance | Use Case |
|-------|-----------|-------------|----------|
| text-embedding-3-large | 3072 | Highest accuracy | Production, high-quality search |
| text-embedding-3-small | 1536 | Balanced | Cost-effective production |
| text-embedding-ada-002 | 1536 | Good baseline | Legacy applications |

### Cohere Embeddings

Cohere offers multilingual and specialized embeddings.

```python
import cohere

co = cohere.Client('your-api-key')

def get_cohere_embedding(text: str, model: str = "embed-english-v3.0") -> List[float]:
    """Generate embeddings using Cohere API."""
    response = co.embed(
        texts=[text],
        model=model,
        input_type="search_document"  # or "search_query"
    )
    return response.embeddings[0]

# Example with input type specification
def embed_documents(texts: List[str]) -> List[List[float]]:
    """Embed documents for indexing."""
    response = co.embed(
        texts=texts,
        model="embed-english-v3.0",
        input_type="search_document"
    )
    return response.embeddings

def embed_query(query: str) -> List[float]:
    """Embed query for searching."""
    response = co.embed(
        texts=[query],
        model="embed-english-v3.0",
        input_type="search_query"
    )
    return response.embeddings[0]

# Multilingual support
multilingual_texts = [
    "Hello world",
    "Bonjour le monde",
    "Hola mundo"
]
embeddings = co.embed(
    texts=multilingual_texts,
    model="embed-multilingual-v3.0"
).embeddings
```

### Custom Open-Source Models

Use Hugging Face transformers for self-hosted embeddings.

```python
from sentence_transformers import SentenceTransformer
import torch

# Load pre-trained model
model = SentenceTransformer('all-MiniLM-L6-v2')  # Fast, 384 dimensions

def get_local_embedding(text: str) -> np.ndarray:
    """Generate embeddings using local model."""
    return model.encode(text, convert_to_numpy=True)

# Batch encoding (more efficient)
documents = [
    "Python programming tutorial",
    "Machine learning basics",
    "Data science handbook"
]
embeddings = model.encode(documents,
                         batch_size=32,
                         show_progress_bar=True)

# GPU acceleration
device = 'cuda' if torch.cuda.is_available() else 'cpu'
model = SentenceTransformer('all-mpnet-base-v2', device=device)

# Popular open-source models:
# - all-MiniLM-L6-v2: Fast, good quality (384 dim)
# - all-mpnet-base-v2: High quality (768 dim)
# - multi-qa-mpnet-base-dot-v1: Optimized for Q&A
# - paraphrase-multilingual-mpnet-base-v2: Multilingual

# Domain-specific models
scientific_model = SentenceTransformer('allenai/scibert_scivocab_uncased')
legal_model = SentenceTransformer('nlpaueb/legal-bert-base-uncased')
```

### Embedding Model Selection Guide

```python
class EmbeddingProvider:
    """Factory for different embedding providers."""

    def __init__(self, provider: str = "openai", **kwargs):
        self.provider = provider
        self.kwargs = kwargs
        self._initialize()

    def _initialize(self):
        if self.provider == "openai":
            self.client = OpenAI(api_key=self.kwargs.get("api_key"))
            self.model = self.kwargs.get("model", "text-embedding-3-small")

        elif self.provider == "cohere":
            self.client = cohere.Client(self.kwargs.get("api_key"))
            self.model = self.kwargs.get("model", "embed-english-v3.0")

        elif self.provider == "local":
            self.client = SentenceTransformer(
                self.kwargs.get("model", "all-MiniLM-L6-v2")
            )

        else:
            raise ValueError(f"Unknown provider: {self.provider}")

    def embed(self, texts: List[str]) -> List[List[float]]:
        """Generate embeddings for texts."""
        if self.provider == "openai":
            response = self.client.embeddings.create(
                model=self.model,
                input=texts
            )
            return [item.embedding for item in response.data]

        elif self.provider == "cohere":
            response = self.client.embed(
                texts=texts,
                model=self.model,
                input_type="search_document"
            )
            return response.embeddings

        elif self.provider == "local":
            return self.client.encode(texts, convert_to_numpy=True).tolist()

# Usage
embedder = EmbeddingProvider(provider="openai", api_key="sk-...")
embeddings = embedder.embed(["text 1", "text 2"])
```

## Hybrid Search

Hybrid search combines semantic search with traditional keyword search for optimal results.

### Why Hybrid Search?

- **Semantic search**: Great for understanding intent and context
- **Keyword search**: Essential for exact matches, acronyms, codes, IDs
- **Hybrid**: Best of both worlds with configurable weights

### BM25 + Vector Search

```python
from rank_bm25 import BM25Okapi
import numpy as np
from typing import List, Dict

class HybridSearch:
    """Hybrid search combining BM25 and vector similarity."""

    def __init__(self, alpha: float = 0.5):
        """
        Initialize hybrid search.

        Args:
            alpha: Weight for semantic score (0-1).
                   1 = pure semantic, 0 = pure keyword
        """
        self.alpha = alpha
        self.documents = []
        self.embeddings = []
        self.bm25 = None

    def index_documents(self, documents: List[Dict]):
        """Index documents for hybrid search."""
        self.documents = documents

        # Prepare for BM25
        tokenized_docs = [doc['text'].lower().split() for doc in documents]
        self.bm25 = BM25Okapi(tokenized_docs)

        # Store embeddings
        self.embeddings = np.array([doc['embedding'] for doc in documents])

    def search(self, query: str, query_embedding: np.ndarray, top_k: int = 10) -> List[Dict]:
        """Perform hybrid search."""
        if not self.documents:
            return []

        # 1. BM25 keyword scores
        tokenized_query = query.lower().split()
        bm25_scores = self.bm25.get_scores(tokenized_query)
        bm25_scores = self._normalize_scores(bm25_scores)

        # 2. Vector similarity scores
        vector_scores = np.dot(self.embeddings, query_embedding)
        vector_scores = self._normalize_scores(vector_scores)

        # 3. Combine scores with alpha weighting
        hybrid_scores = (
            self.alpha * vector_scores +
            (1 - self.alpha) * bm25_scores
        )

        # 4. Get top-k results
        top_indices = np.argsort(hybrid_scores)[-top_k:][::-1]

        results = []
        for idx in top_indices:
            doc = self.documents[idx]
            results.append({
                **doc,
                'score': float(hybrid_scores[idx]),
                'bm25_score': float(bm25_scores[idx]),
                'vector_score': float(vector_scores[idx])
            })

        return results

    def _normalize_scores(self, scores: np.ndarray) -> np.ndarray:
        """Normalize scores to 0-1 range."""
        min_score = scores.min()
        max_score = scores.max()
        if max_score - min_score == 0:
            return np.zeros_like(scores)
        return (scores - min_score) / (max_score - min_score)

# Example usage
hybrid_engine = HybridSearch(alpha=0.7)  # 70% semantic, 30% keyword

documents = [
    {
        'id': 'doc1',
        'text': 'Machine learning algorithms for classification',
        'embedding': np.random.rand(384)
    },
    {
        'id': 'doc2',
        'text': 'Deep neural networks tutorial',
        'embedding': np.random.rand(384)
    }
]

hybrid_engine.index_documents(documents)

query = "ML classification techniques"
query_emb = np.random.rand(384)
results = hybrid_engine.search(query, query_emb, top_k=5)

for result in results:
    print(f"{result['id']}: {result['score']:.3f} "
          f"(vector: {result['vector_score']:.3f}, bm25: {result['bm25_score']:.3f})")
```

### Reciprocal Rank Fusion (RRF)

Advanced fusion technique that combines rankings instead of scores.

```python
def reciprocal_rank_fusion(rankings: List[List[str]], k: int = 60) -> List[str]:
    """
    Combine multiple rankings using RRF algorithm.

    Args:
        rankings: List of ranked document IDs from different search methods
        k: Constant for RRF formula (typically 60)

    Returns:
        Fused ranking
    """
    rrf_scores = {}

    for ranking in rankings:
        for rank, doc_id in enumerate(ranking, start=1):
            if doc_id not in rrf_scores:
                rrf_scores[doc_id] = 0
            rrf_scores[doc_id] += 1 / (k + rank)

    # Sort by RRF score
    return sorted(rrf_scores.keys(), key=lambda x: rrf_scores[x], reverse=True)

# Example
vector_results = ['doc1', 'doc3', 'doc2', 'doc5']
bm25_results = ['doc2', 'doc1', 'doc4', 'doc3']
fused_results = reciprocal_rank_fusion([vector_results, bm25_results])
print(fused_results)  # ['doc1', 'doc2', 'doc3', ...]
```

## Performance Optimization

### Vector Database Integration

For production-scale semantic search, use specialized vector databases.

**Pinecone:**
```python
import pinecone
from pinecone import Pinecone, ServerlessSpec

# Initialize Pinecone
pc = Pinecone(api_key="your-api-key")

# Create index
index_name = "semantic-search"
if index_name not in pc.list_indexes().names():
    pc.create_index(
        name=index_name,
        dimension=1536,
        metric="cosine",
        spec=ServerlessSpec(
            cloud="aws",
            region="us-east-1"
        )
    )

index = pc.Index(index_name)

# Upsert vectors
vectors = [
    {
        "id": "doc1",
        "values": embedding1,
        "metadata": {"text": "Machine learning tutorial", "category": "AI"}
    },
    {
        "id": "doc2",
        "values": embedding2,
        "metadata": {"text": "Deep learning basics", "category": "AI"}
    }
]
index.upsert(vectors=vectors)

# Query
query_results = index.query(
    vector=query_embedding,
    top_k=10,
    include_metadata=True
)

for match in query_results['matches']:
    print(f"{match['id']}: {match['score']:.3f} - {match['metadata']['text']}")
```

**Weaviate:**
```python
import weaviate
from weaviate.classes.init import Auth

# Connect to Weaviate
client = weaviate.connect_to_wcs(
    cluster_url="https://your-cluster.weaviate.network",
    auth_credentials=Auth.api_key("your-api-key")
)

# Create collection
from weaviate.classes.config import Configure, Property, DataType

client.collections.create(
    name="Documents",
    vectorizer_config=Configure.Vectorizer.text2vec_openai(),
    properties=[
        Property(name="title", data_type=DataType.TEXT),
        Property(name="content", data_type=DataType.TEXT),
        Property(name="category", data_type=DataType.TEXT)
    ]
)

# Insert documents
documents_collection = client.collections.get("Documents")

documents_collection.data.insert_many([
    {
        "title": "AI Guide",
        "content": "Complete guide to artificial intelligence",
        "category": "technology"
    },
    {
        "title": "ML Tutorial",
        "content": "Machine learning fundamentals",
        "category": "education"
    }
])

# Semantic search
response = documents_collection.query.near_text(
    query="artificial intelligence tutorial",
    limit=5
)

for obj in response.objects:
    print(f"{obj.properties['title']}: {obj.properties['content']}")
```

**Qdrant:**
```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct

# Initialize client
client = QdrantClient(url="http://localhost:6333")

# Create collection
collection_name = "my_documents"
client.create_collection(
    collection_name=collection_name,
    vectors_config=VectorParams(size=384, distance=Distance.COSINE)
)

# Upload points
points = [
    PointStruct(
        id=1,
        vector=embedding1.tolist(),
        payload={"text": "Machine learning tutorial", "category": "AI"}
    ),
    PointStruct(
        id=2,
        vector=embedding2.tolist(),
        payload={"text": "Deep learning guide", "category": "AI"}
    )
]
client.upsert(collection_name=collection_name, points=points)

# Search
search_result = client.search(
    collection_name=collection_name,
    query_vector=query_embedding.tolist(),
    limit=5
)

for hit in search_result:
    print(f"ID: {hit.id}, Score: {hit.score:.3f}, Text: {hit.payload['text']}")
```

### Approximate Nearest Neighbors (ANN)

For large-scale search, use ANN algorithms for speed.

**FAISS (Facebook AI Similarity Search):**
```python
import faiss
import numpy as np

# Create index
dimension = 384
index = faiss.IndexFlatIP(dimension)  # Inner product (for normalized vectors)

# For large datasets, use IVF (Inverted File Index)
nlist = 100  # number of clusters
quantizer = faiss.IndexFlatIP(dimension)
index = faiss.IndexIVFFlat(quantizer, dimension, nlist)

# Train index (required for IVF)
training_vectors = np.random.rand(10000, dimension).astype('float32')
index.train(training_vectors)

# Add vectors
index.add(training_vectors)

# Search
k = 10  # top-k results
query_vector = np.random.rand(1, dimension).astype('float32')
distances, indices = index.search(query_vector, k)

print(f"Top {k} results:")
for i, (dist, idx) in enumerate(zip(distances[0], indices[0])):
    print(f"{i+1}. Index: {idx}, Similarity: {dist:.4f}")

# Save and load index
faiss.write_index(index, "vector_index.faiss")
loaded_index = faiss.read_index("vector_index.faiss")
```

**HNSW (Hierarchical Navigable Small World):**
```python
import hnswlib

# Initialize index
dimension = 384
num_elements = 10000

index = hnswlib.Index(space='cosine', dim=dimension)
index.init_index(max_elements=num_elements, ef_construction=200, M=16)

# Add items
data = np.random.rand(num_elements, dimension).astype('float32')
ids = np.arange(num_elements)
index.add_items(data, ids)

# Query
query = np.random.rand(1, dimension).astype('float32')
labels, distances = index.knn_query(query, k=10)

print(f"Nearest neighbors: {labels[0]}")
print(f"Distances: {distances[0]}")

# Save and load
index.save_index("hnsw_index.bin")
loaded_index = hnswlib.Index(space='cosine', dim=dimension)
loaded_index.load_index("hnsw_index.bin")
```

### Caching Strategies

```python
from functools import lru_cache
import hashlib
import pickle
from typing import List

class EmbeddingCache:
    """Cache embeddings to reduce API calls."""

    def __init__(self, cache_file: str = "embeddings_cache.pkl"):
        self.cache_file = cache_file
        self.cache = self._load_cache()

    def _load_cache(self) -> dict:
        try:
            with open(self.cache_file, 'rb') as f:
                return pickle.load(f)
        except FileNotFoundError:
            return {}

    def _save_cache(self):
        with open(self.cache_file, 'wb') as f:
            pickle.dump(self.cache, f)

    def _hash_text(self, text: str) -> str:
        return hashlib.md5(text.encode()).hexdigest()

    def get_embedding(self, text: str, embed_func) -> List[float]:
        """Get embedding with caching."""
        cache_key = self._hash_text(text)

        if cache_key in self.cache:
            return self.cache[cache_key]

        # Generate new embedding
        embedding = embed_func(text)
        self.cache[cache_key] = embedding
        self._save_cache()

        return embedding

# Usage
cache = EmbeddingCache()

def get_openai_embedding_cached(text: str) -> List[float]:
    return cache.get_embedding(text, lambda t: get_openai_embedding(t))

embedding = get_openai_embedding_cached("sample text")
```

## Complete Implementation Examples

### Full-Stack Semantic Search Application

```python
from dataclasses import dataclass
from typing import List, Optional
import numpy as np
from sentence_transformers import SentenceTransformer
import faiss
import json

@dataclass
class SearchResult:
    """Search result with metadata."""
    id: str
    text: str
    score: float
    metadata: dict

class ProductionSemanticSearch:
    """Production-ready semantic search system."""

    def __init__(self, model_name: str = "all-MiniLM-L6-v2"):
        self.model = SentenceTransformer(model_name)
        self.dimension = self.model.get_sentence_embedding_dimension()
        self.index = None
        self.documents = []
        self.metadata = []

    def build_index(self, documents: List[dict], use_gpu: bool = False):
        """Build FAISS index from documents."""
        print(f"Building index for {len(documents)} documents...")

        # Store documents and metadata
        self.documents = [doc['text'] for doc in documents]
        self.metadata = [doc.get('metadata', {}) for doc in documents]

        # Generate embeddings
        embeddings = self.model.encode(
            self.documents,
            batch_size=32,
            show_progress_bar=True,
            convert_to_numpy=True
        )

        # Normalize for cosine similarity
        faiss.normalize_L2(embeddings)

        # Create FAISS index
        if use_gpu and faiss.get_num_gpus() > 0:
            self.index = faiss.IndexFlatIP(self.dimension)
            self.index = faiss.index_cpu_to_gpu(
                faiss.StandardGpuResources(), 0, self.index
            )
        else:
            # Use IVF for large datasets
            if len(documents) > 10000:
                nlist = min(100, len(documents) // 100)
                quantizer = faiss.IndexFlatIP(self.dimension)
                self.index = faiss.IndexIVFFlat(
                    quantizer, self.dimension, nlist
                )
                self.index.train(embeddings)
            else:
                self.index = faiss.IndexFlatIP(self.dimension)

        self.index.add(embeddings)
        print(f"Index built successfully with {self.index.ntotal} vectors")

    def search(
        self,
        query: str,
        top_k: int = 10,
        filter_metadata: Optional[dict] = None
    ) -> List[SearchResult]:
        """Search for similar documents."""
        if self.index is None:
            raise ValueError("Index not built. Call build_index() first.")

        # Generate query embedding
        query_embedding = self.model.encode(
            [query],
            convert_to_numpy=True
        )
        faiss.normalize_L2(query_embedding)

        # Search
        scores, indices = self.index.search(query_embedding, top_k * 2)

        # Filter and format results
        results = []
        for score, idx in zip(scores[0], indices[0]):
            if idx == -1:  # Invalid index
                continue

            metadata = self.metadata[idx]

            # Apply metadata filter
            if filter_metadata:
                if not all(metadata.get(k) == v for k, v in filter_metadata.items()):
                    continue

            results.append(SearchResult(
                id=str(idx),
                text=self.documents[idx],
                score=float(score),
                metadata=metadata
            ))

            if len(results) >= top_k:
                break

        return results

    def save(self, path: str):
        """Save index and documents."""
        if self.index is None:
            raise ValueError("No index to save")

        faiss.write_index(self.index, f"{path}.faiss")

        with open(f"{path}.json", 'w') as f:
            json.dump({
                'documents': self.documents,
                'metadata': self.metadata
            }, f)

        print(f"Index saved to {path}")

    def load(self, path: str):
        """Load index and documents."""
        self.index = faiss.read_index(f"{path}.faiss")

        with open(f"{path}.json", 'r') as f:
            data = json.load(f)
            self.documents = data['documents']
            self.metadata = data['metadata']

        print(f"Index loaded from {path}")

# Example usage
if __name__ == "__main__":
    # Sample documents
    documents = [
        {
            "text": "Python is a high-level programming language",
            "metadata": {"category": "programming", "language": "python"}
        },
        {
            "text": "Machine learning models can predict outcomes",
            "metadata": {"category": "AI", "topic": "machine-learning"}
        },
        {
            "text": "Deep neural networks use multiple layers",
            "metadata": {"category": "AI", "topic": "deep-learning"}
        },
        {
            "text": "JavaScript runs in web browsers",
            "metadata": {"category": "programming", "language": "javascript"}
        }
    ]

    # Initialize and build index
    search_engine = ProductionSemanticSearch()
    search_engine.build_index(documents)

    # Search
    results = search_engine.search(
        query="artificial intelligence and neural networks",
        top_k=3
    )

    print("\nSearch Results:")
    for i, result in enumerate(results, 1):
        print(f"{i}. [{result.score:.3f}] {result.text}")
        print(f"   Metadata: {result.metadata}")

    # Save index
    search_engine.save("semantic_search_index")

    # Load index
    new_engine = ProductionSemanticSearch()
    new_engine.load("semantic_search_index")
```

### FastAPI REST API

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import List, Optional
import uvicorn

app = FastAPI(title="Semantic Search API")

# Initialize search engine
search_engine = ProductionSemanticSearch()

class Document(BaseModel):
    text: str
    metadata: Optional[dict] = {}

class SearchQuery(BaseModel):
    query: str
    top_k: int = 10
    filter_metadata: Optional[dict] = None

class SearchResponse(BaseModel):
    results: List[dict]
    query: str
    num_results: int

@app.post("/index")
async def index_documents(documents: List[Document]):
    """Index documents for semantic search."""
    try:
        docs = [doc.dict() for doc in documents]
        search_engine.build_index(docs)
        return {"status": "success", "num_documents": len(documents)}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/search", response_model=SearchResponse)
async def search(query: SearchQuery):
    """Perform semantic search."""
    try:
        results = search_engine.search(
            query=query.query,
            top_k=query.top_k,
            filter_metadata=query.filter_metadata
        )

        return SearchResponse(
            results=[
                {
                    "id": r.id,
                    "text": r.text,
                    "score": r.score,
                    "metadata": r.metadata
                }
                for r in results
            ],
            query=query.query,
            num_results=len(results)
        )
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/health")
async def health_check():
    """Health check endpoint."""
    return {
        "status": "healthy",
        "index_size": search_engine.index.ntotal if search_engine.index else 0
    }

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

## Best Practices

### 1. Choose the Right Embedding Model

- **General purpose**: OpenAI text-embedding-3-small or all-MiniLM-L6-v2
- **High accuracy**: OpenAI text-embedding-3-large or all-mpnet-base-v2
- **Multilingual**: Cohere embed-multilingual-v3.0
- **Domain-specific**: Fine-tuned models for legal, scientific, etc.

### 2. Optimize Chunking Strategy

```python
def smart_chunk_text(text: str, max_length: int = 512, overlap: int = 50) -> List[str]:
    """Chunk text intelligently at sentence boundaries."""
    sentences = text.split('. ')
    chunks = []
    current_chunk = []
    current_length = 0

    for sentence in sentences:
        sentence_length = len(sentence.split())

        if current_length + sentence_length > max_length and current_chunk:
            chunks.append('. '.join(current_chunk) + '.')
            # Keep last sentences for overlap
            overlap_sentences = current_chunk[-overlap:] if overlap else []
            current_chunk = overlap_sentences + [sentence]
            current_length = sum(len(s.split()) for s in current_chunk)
        else:
            current_chunk.append(sentence)
            current_length += sentence_length

    if current_chunk:
        chunks.append('. '.join(current_chunk))

    return chunks
```

### 3. Monitor and Evaluate

```python
def evaluate_search_quality(
    queries: List[str],
    relevant_docs: List[List[str]],
    search_func
) -> dict:
    """Evaluate search quality with metrics."""
    total_precision = 0
    total_recall = 0
    total_mrr = 0

    for query, relevant in zip(queries, relevant_docs):
        results = search_func(query, top_k=10)
        result_ids = [r.id for r in results]

        # Precision
        relevant_retrieved = len(set(result_ids) & set(relevant))
        precision = relevant_retrieved / len(result_ids) if result_ids else 0
        total_precision += precision

        # Recall
        recall = relevant_retrieved / len(relevant) if relevant else 0
        total_recall += recall

        # MRR (Mean Reciprocal Rank)
        for i, doc_id in enumerate(result_ids, 1):
            if doc_id in relevant:
                total_mrr += 1 / i
                break

    n = len(queries)
    return {
        "precision": total_precision / n,
        "recall": total_recall / n,
        "mrr": total_mrr / n
    }
```

### 4. Handle Production Scale

- Use vector databases (Pinecone, Weaviate, Qdrant) for >100K documents
- Implement caching for frequently searched queries
- Batch embedding generation
- Monitor API rate limits and costs
- Implement fallback to keyword search

### 5. Security and Privacy

- Sanitize user queries
- Implement rate limiting
- Use API key rotation
- Consider on-premise embedding models for sensitive data
- Log searches for abuse detection

---

**Next Steps:**
- [Chat Integration](./chat-search.md) - Add conversational search
- [Content Enrichment](./content-enrichment.md) - Enhance content with AI
