# Chat-Powered Search

Integrate conversational AI with search to create interactive, context-aware search experiences through natural language conversations.

## Table of Contents

- [Overview](#overview)
- [Conversational Search Architecture](#conversational-search-architecture)
- [Natural Language Query Processing](#natural-language-query-processing)
- [Context-Aware Responses](#context-aware-responses)
- [Streaming Responses](#streaming-responses)
- [Platform Integrations](#platform-integrations)
- [Complete Chatbot Examples](#complete-chatbot-examples)
- [Best Practices](#best-practices)

## Overview

Chat-powered search transforms traditional search into an interactive conversation where users can refine queries, ask follow-up questions, and receive contextualized answers drawn from your search index.

### Key Features

- **Natural Language Understanding**: Parse complex queries with intent recognition
- **Conversational Context**: Maintain conversation history for follow-ups
- **Streaming Responses**: Real-time token streaming for better UX
- **Source Attribution**: Link answers to original documents
- **Multi-turn Conversations**: Handle complex information-seeking dialogues

## Conversational Search Architecture

### System Design

```
User Query → Intent Analysis → Query Expansion → Semantic Search
   ↓
Context Retrieval → LLM Processing → Response Generation → Streaming
   ↓
Citation Linking → Response Delivery
```

### Core Components

```python
from dataclasses import dataclass
from typing import List, Optional, Dict
from datetime import datetime
import json

@dataclass
class Message:
    """Conversation message."""
    role: str  # 'user', 'assistant', 'system'
    content: str
    timestamp: datetime
    metadata: Optional[Dict] = None

@dataclass
class SearchContext:
    """Search context for conversation."""
    query: str
    results: List[Dict]
    conversation_history: List[Message]
    user_intent: Optional[str] = None

class ConversationalSearchEngine:
    """Main engine for chat-powered search."""

    def __init__(self, search_engine, llm_client):
        self.search_engine = search_engine
        self.llm_client = llm_client
        self.conversations = {}  # session_id -> conversation history

    def process_message(
        self,
        session_id: str,
        user_message: str,
        stream: bool = False
    ):
        """Process a user message and return response."""
        # Get or create conversation history
        if session_id not in self.conversations:
            self.conversations[session_id] = []

        # Add user message to history
        self.conversations[session_id].append(
            Message(
                role="user",
                content=user_message,
                timestamp=datetime.now()
            )
        )

        # Analyze intent and extract search query
        search_query = self._extract_search_query(
            user_message,
            self.conversations[session_id]
        )

        # Perform semantic search
        search_results = self.search_engine.search(
            query=search_query,
            top_k=5
        )

        # Generate response with LLM
        context = SearchContext(
            query=search_query,
            results=search_results,
            conversation_history=self.conversations[session_id]
        )

        if stream:
            return self._generate_streaming_response(context)
        else:
            return self._generate_response(context)

    def _extract_search_query(
        self,
        user_message: str,
        history: List[Message]
    ) -> str:
        """Extract or reformulate search query from conversation."""
        # Use LLM to understand context and create search query
        context = "\n".join([
            f"{msg.role}: {msg.content}"
            for msg in history[-5:]  # Last 5 messages
        ])

        prompt = f"""Based on this conversation:
{context}

Latest message: {user_message}

Extract the key information needed for a search query.
If this is a follow-up question, incorporate context from previous messages.
Return only the search query, no explanation.
"""

        response = self.llm_client.generate(prompt, max_tokens=100)
        return response.strip()

    def _generate_response(self, context: SearchContext) -> str:
        """Generate response using LLM."""
        # Format search results for LLM
        sources = "\n\n".join([
            f"[{i+1}] {result['text']}\nSource: {result.get('metadata', {}).get('source', 'Unknown')}"
            for i, result in enumerate(context.results)
        ])

        # Build prompt
        prompt = self._build_prompt(context, sources)

        # Generate response
        response = self.llm_client.generate(prompt, max_tokens=500)

        # Add to conversation history
        self.conversations[context.conversation_history[0].metadata.get('session_id')].append(
            Message(
                role="assistant",
                content=response,
                timestamp=datetime.now(),
                metadata={"sources": context.results}
            )
        )

        return response

    def _generate_streaming_response(self, context: SearchContext):
        """Generate streaming response."""
        sources = "\n\n".join([
            f"[{i+1}] {result['text']}"
            for i, result in enumerate(context.results)
        ])

        prompt = self._build_prompt(context, sources)

        # Stream response
        for chunk in self.llm_client.stream_generate(prompt, max_tokens=500):
            yield chunk

    def _build_prompt(self, context: SearchContext, sources: str) -> str:
        """Build prompt for LLM."""
        conversation = "\n".join([
            f"{msg.role.upper()}: {msg.content}"
            for msg in context.conversation_history[-5:]
        ])

        return f"""You are a helpful search assistant. Answer the user's question based on the search results below.

SEARCH RESULTS:
{sources}

CONVERSATION HISTORY:
{conversation}

Instructions:
- Provide a clear, accurate answer based on the search results
- Cite sources using [1], [2], etc.
- If the search results don't contain the answer, say so
- Be conversational and helpful
- For follow-up questions, maintain context from the conversation

Answer:"""
```

## Natural Language Query Processing

### Intent Recognition

```python
from enum import Enum
from typing import Tuple
import re

class QueryIntent(Enum):
    """Types of search intents."""
    FACTUAL = "factual"  # "What is...?"
    HOW_TO = "how_to"  # "How do I...?"
    COMPARISON = "comparison"  # "X vs Y"
    RECOMMENDATION = "recommendation"  # "Best X for Y"
    EXPLANATION = "explanation"  # "Why does...?"
    DEFINITION = "definition"  # "Define X"
    TROUBLESHOOTING = "troubleshooting"  # "X not working"

class IntentClassifier:
    """Classify user query intent."""

    INTENT_PATTERNS = {
        QueryIntent.FACTUAL: [
            r"^what is",
            r"^what are",
            r"^who is",
            r"^when",
            r"^where"
        ],
        QueryIntent.HOW_TO: [
            r"^how to",
            r"^how do i",
            r"^how can i",
            r"steps to"
        ],
        QueryIntent.COMPARISON: [
            r"\bvs\b",
            r"\bversus\b",
            r"compare",
            r"difference between",
            r"better than"
        ],
        QueryIntent.RECOMMENDATION: [
            r"^best",
            r"recommend",
            r"suggest",
            r"top \d+"
        ],
        QueryIntent.EXPLANATION: [
            r"^why",
            r"^explain",
            r"reason for"
        ],
        QueryIntent.DEFINITION: [
            r"^define",
            r"^definition of",
            r"meaning of"
        ],
        QueryIntent.TROUBLESHOOTING: [
            r"not working",
            r"error",
            r"fix",
            r"broken",
            r"problem with"
        ]
    }

    def classify(self, query: str) -> Tuple[QueryIntent, float]:
        """Classify query intent with confidence score."""
        query_lower = query.lower()

        # Check pattern matches
        for intent, patterns in self.INTENT_PATTERNS.items():
            for pattern in patterns:
                if re.search(pattern, query_lower):
                    return intent, 0.9

        # Default to factual
        return QueryIntent.FACTUAL, 0.5

# Usage
classifier = IntentClassifier()
intent, confidence = classifier.classify("How do I implement semantic search?")
print(f"Intent: {intent.value}, Confidence: {confidence}")
```

### Query Expansion

```python
from openai import OpenAI

class QueryExpander:
    """Expand queries for better search results."""

    def __init__(self, llm_client: OpenAI):
        self.client = llm_client

    def expand_query(self, original_query: str, context: List[Message] = None) -> List[str]:
        """Generate expanded query variations."""
        prompt = f"""Generate 3 alternative search queries for: "{original_query}"

Requirements:
- Keep the same intent
- Use synonyms and related terms
- Make queries more specific or more general
- Return one query per line, no numbering

Queries:"""

        if context:
            recent_context = "\n".join([m.content for m in context[-3:]])
            prompt = f"Context:\n{recent_context}\n\n{prompt}"

        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}],
            max_tokens=150,
            temperature=0.7
        )

        expanded = response.choices[0].message.content.strip().split('\n')
        return [original_query] + [q.strip() for q in expanded if q.strip()]

# Usage
expander = QueryExpander(OpenAI(api_key="sk-..."))
queries = expander.expand_query("machine learning tutorial")
# Returns: ["machine learning tutorial", "ML guide for beginners",
#           "introduction to artificial intelligence", "ML course"]
```

### Entity Extraction

```python
import spacy

class EntityExtractor:
    """Extract entities from queries."""

    def __init__(self):
        self.nlp = spacy.load("en_core_web_sm")

    def extract_entities(self, text: str) -> Dict[str, List[str]]:
        """Extract named entities and keywords."""
        doc = self.nlp(text)

        entities = {
            "persons": [],
            "organizations": [],
            "locations": [],
            "dates": [],
            "products": [],
            "keywords": []
        }

        for ent in doc.ents:
            if ent.label_ == "PERSON":
                entities["persons"].append(ent.text)
            elif ent.label_ == "ORG":
                entities["organizations"].append(ent.text)
            elif ent.label_ == "GPE":
                entities["locations"].append(ent.text)
            elif ent.label_ == "DATE":
                entities["dates"].append(ent.text)
            elif ent.label_ == "PRODUCT":
                entities["products"].append(ent.text)

        # Extract keywords (nouns and proper nouns)
        entities["keywords"] = [
            token.text for token in doc
            if token.pos_ in ["NOUN", "PROPN"] and not token.is_stop
        ]

        return entities

# Usage
extractor = EntityExtractor()
entities = extractor.extract_entities("Show me OpenAI tutorials from 2024")
# Returns: {'organizations': ['OpenAI'], 'dates': ['2024'], ...}
```

## Context-Aware Responses

### Conversation Memory

```python
from collections import deque
from typing import Deque
import pickle

class ConversationMemory:
    """Manage conversation context and history."""

    def __init__(self, max_messages: int = 10, max_tokens: int = 2000):
        self.max_messages = max_messages
        self.max_tokens = max_tokens
        self.messages: Deque[Message] = deque(maxlen=max_messages)
        self.metadata = {}

    def add_message(self, message: Message):
        """Add message to history."""
        self.messages.append(message)
        self._trim_by_tokens()

    def get_context(self, num_messages: int = None) -> List[Message]:
        """Get recent conversation context."""
        if num_messages is None:
            return list(self.messages)
        return list(self.messages)[-num_messages:]

    def _trim_by_tokens(self):
        """Trim messages to stay within token limit."""
        total_tokens = sum(len(m.content.split()) * 1.3 for m in self.messages)

        while total_tokens > self.max_tokens and len(self.messages) > 1:
            removed = self.messages.popleft()
            total_tokens -= len(removed.content.split()) * 1.3

    def update_metadata(self, key: str, value):
        """Store metadata about the conversation."""
        self.metadata[key] = value

    def save(self, filepath: str):
        """Save conversation to disk."""
        with open(filepath, 'wb') as f:
            pickle.dump({
                'messages': list(self.messages),
                'metadata': self.metadata
            }, f)

    def load(self, filepath: str):
        """Load conversation from disk."""
        with open(filepath, 'rb') as f:
            data = pickle.load(f)
            self.messages = deque(data['messages'], maxlen=self.max_messages)
            self.metadata = data['metadata']
```

### Contextual Query Reformulation

```python
class ContextualQueryReformulator:
    """Reformulate queries based on conversation context."""

    def __init__(self, llm_client):
        self.client = llm_client

    def reformulate(
        self,
        current_query: str,
        conversation_history: List[Message]
    ) -> str:
        """Reformulate query with context."""
        if not conversation_history:
            return current_query

        # Build context
        context = self._build_context(conversation_history[-5:])

        prompt = f"""Given this conversation context, reformulate the latest query into a standalone search query.

CONVERSATION:
{context}

LATEST QUERY: {current_query}

Reformulated query (standalone, no pronouns like 'it', 'that', 'this'):"""

        response = self.client.chat.completions.create(
            model="gpt-3.5-turbo",
            messages=[{"role": "user", "content": prompt}],
            max_tokens=100,
            temperature=0.3
        )

        reformulated = response.choices[0].message.content.strip()
        return reformulated if reformulated else current_query

    def _build_context(self, messages: List[Message]) -> str:
        """Build context string from messages."""
        return "\n".join([
            f"{msg.role.upper()}: {msg.content}"
            for msg in messages
        ])

# Example usage
reformulator = ContextualQueryReformulator(OpenAI(api_key="sk-..."))

history = [
    Message(role="user", content="Tell me about Python", timestamp=datetime.now()),
    Message(role="assistant", content="Python is a programming language...", timestamp=datetime.now()),
    Message(role="user", content="How do I install it?", timestamp=datetime.now())
]

# "How do I install it?" becomes "How do I install Python?"
reformulated = reformulator.reformulate("How do I install it?", history)
```

## Streaming Responses

### OpenAI Streaming

```python
from openai import OpenAI
from typing import Iterator

class StreamingChatSearch:
    """Chat search with streaming responses."""

    def __init__(self, api_key: str, search_engine):
        self.client = OpenAI(api_key=api_key)
        self.search_engine = search_engine

    def search_and_respond(
        self,
        query: str,
        conversation_history: List[Dict] = None
    ) -> Iterator[str]:
        """Perform search and stream response."""
        # 1. Perform search
        search_results = self.search_engine.search(query, top_k=5)

        # 2. Format context
        context = self._format_search_results(search_results)

        # 3. Build messages
        messages = [
            {
                "role": "system",
                "content": f"""You are a helpful search assistant. Answer based on these search results:

{context}

Cite sources using [1], [2], etc. If results don't contain the answer, say so."""
            }
        ]

        if conversation_history:
            messages.extend(conversation_history)

        messages.append({"role": "user", "content": query})

        # 4. Stream response
        stream = self.client.chat.completions.create(
            model="gpt-4",
            messages=messages,
            stream=True,
            max_tokens=500,
            temperature=0.7
        )

        for chunk in stream:
            if chunk.choices[0].delta.content is not None:
                yield chunk.choices[0].delta.content

    def _format_search_results(self, results: List[Dict]) -> str:
        """Format search results for LLM context."""
        formatted = []
        for i, result in enumerate(results, 1):
            formatted.append(
                f"[{i}] {result['text']}\n"
                f"Source: {result.get('metadata', {}).get('url', 'N/A')}"
            )
        return "\n\n".join(formatted)

# Usage
chat_search = StreamingChatSearch(api_key="sk-...", search_engine=search_engine)

print("Response: ", end="", flush=True)
for chunk in chat_search.search_and_respond("What is machine learning?"):
    print(chunk, end="", flush=True)
print()
```

### Anthropic Claude Streaming

```python
from anthropic import Anthropic

class ClaudeStreamingSearch:
    """Chat search with Claude streaming."""

    def __init__(self, api_key: str, search_engine):
        self.client = Anthropic(api_key=api_key)
        self.search_engine = search_engine

    def search_and_respond(
        self,
        query: str,
        conversation_history: List[Dict] = None
    ) -> Iterator[str]:
        """Search and stream response with Claude."""
        # Perform search
        search_results = self.search_engine.search(query, top_k=5)
        context = self._format_results(search_results)

        # Build conversation
        messages = conversation_history or []
        messages.append({"role": "user", "content": query})

        # Stream response
        with self.client.messages.stream(
            model="claude-3-5-sonnet-20241022",
            max_tokens=1024,
            system=f"""You are a helpful search assistant. Use these search results to answer:

{context}

Cite sources with [1], [2], etc.""",
            messages=messages
        ) as stream:
            for text in stream.text_stream:
                yield text

    def _format_results(self, results: List[Dict]) -> str:
        """Format search results."""
        return "\n\n".join([
            f"[{i+1}] {r['text']}"
            for i, r in enumerate(results)
        ])

# Usage
claude_search = ClaudeStreamingSearch(api_key="sk-ant-...", search_engine=search_engine)

for chunk in claude_search.search_and_respond("Explain neural networks"):
    print(chunk, end="", flush=True)
```

### Server-Sent Events (SSE) for Web

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from typing import AsyncIterator
import asyncio

app = FastAPI()

async def generate_response(query: str) -> AsyncIterator[str]:
    """Generate streaming response."""
    # Perform search
    results = search_engine.search(query, top_k=5)
    context = format_results(results)

    # Stream from LLM
    async for chunk in async_llm_stream(query, context):
        # Format as SSE
        yield f"data: {json.dumps({'content': chunk})}\n\n"

@app.get("/stream-search")
async def stream_search(query: str):
    """Endpoint for streaming search responses."""
    return StreamingResponse(
        generate_response(query),
        media_type="text/event-stream"
    )

# Client-side JavaScript
"""
const eventSource = new EventSource('/stream-search?query=what+is+AI');

eventSource.onmessage = (event) => {
    const data = JSON.parse(event.data);
    document.getElementById('response').innerHTML += data.content;
};

eventSource.onerror = () => {
    eventSource.close();
};
"""
```

## Platform Integrations

### ChatGPT Plugin

```python
from fastapi import FastAPI, Request
from pydantic import BaseModel
import yaml

app = FastAPI()

# Plugin manifest
@app.get("/.well-known/ai-plugin.json")
async def plugin_manifest():
    """ChatGPT plugin manifest."""
    return {
        "schema_version": "v1",
        "name_for_human": "Semantic Search",
        "name_for_model": "semantic_search",
        "description_for_human": "Search through documents using natural language",
        "description_for_model": "Plugin for semantic search across document collections. Use it to find relevant information based on natural language queries.",
        "auth": {
            "type": "user_http",
            "authorization_type": "bearer"
        },
        "api": {
            "type": "openapi",
            "url": "https://your-domain.com/openapi.yaml"
        },
        "logo_url": "https://your-domain.com/logo.png",
        "contact_email": "support@your-domain.com",
        "legal_info_url": "https://your-domain.com/legal"
    }

# OpenAPI specification
@app.get("/openapi.yaml")
async def openapi_spec():
    """OpenAPI specification for ChatGPT."""
    spec = {
        "openapi": "3.0.1",
        "info": {
            "title": "Semantic Search API",
            "description": "API for semantic search",
            "version": "v1"
        },
        "servers": [{"url": "https://your-domain.com"}],
        "paths": {
            "/search": {
                "post": {
                    "operationId": "searchDocuments",
                    "summary": "Search documents semantically",
                    "requestBody": {
                        "required": True,
                        "content": {
                            "application/json": {
                                "schema": {
                                    "type": "object",
                                    "properties": {
                                        "query": {
                                            "type": "string",
                                            "description": "Natural language search query"
                                        },
                                        "top_k": {
                                            "type": "integer",
                                            "default": 5
                                        }
                                    },
                                    "required": ["query"]
                                }
                            }
                        }
                    },
                    "responses": {
                        "200": {
                            "description": "Search results",
                            "content": {
                                "application/json": {
                                    "schema": {
                                        "type": "object",
                                        "properties": {
                                            "results": {
                                                "type": "array",
                                                "items": {
                                                    "type": "object",
                                                    "properties": {
                                                        "text": {"type": "string"},
                                                        "score": {"type": "number"},
                                                        "source": {"type": "string"}
                                                    }
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    return yaml.dump(spec)

@app.post("/search")
async def search_for_chatgpt(request: Request):
    """Search endpoint for ChatGPT plugin."""
    data = await request.json()
    query = data.get("query")
    top_k = data.get("top_k", 5)

    results = search_engine.search(query, top_k=top_k)

    return {
        "results": [
            {
                "text": r["text"][:200] + "...",  # Truncate for ChatGPT
                "score": r["score"],
                "source": r.get("metadata", {}).get("url", "N/A")
            }
            for r in results
        ]
    }
```

### Slack Bot

```python
from slack_bolt import App
from slack_bolt.adapter.socket_mode import SocketModeHandler
import os

# Initialize Slack app
app = App(token=os.environ.get("SLACK_BOT_TOKEN"))

# Global search engine instance
search_engine = None  # Initialize your search engine

@app.event("app_mention")
def handle_mention(event, say):
    """Handle @mentions of the bot."""
    user_message = event["text"]
    # Remove bot mention from message
    query = user_message.split(">", 1)[-1].strip()

    # Perform search
    results = search_engine.search(query, top_k=3)

    # Format response
    response = f"*Search results for:* {query}\n\n"
    for i, result in enumerate(results, 1):
        response += f"{i}. {result['text'][:150]}...\n"
        response += f"   _Score: {result['score']:.2f}_\n\n"

    say(response)

@app.command("/search")
def handle_search_command(ack, command, say):
    """Handle /search slash command."""
    ack()

    query = command["text"]
    if not query:
        say("Please provide a search query. Usage: `/search your query here`")
        return

    # Perform search
    results = search_engine.search(query, top_k=5)

    # Build Slack blocks for rich formatting
    blocks = [
        {
            "type": "section",
            "text": {
                "type": "mrkdwn",
                "text": f"*Search results for:* {query}"
            }
        },
        {"type": "divider"}
    ]

    for i, result in enumerate(results, 1):
        blocks.append({
            "type": "section",
            "text": {
                "type": "mrkdwn",
                "text": f"*{i}. {result.get('metadata', {}).get('title', 'Result')}*\n{result['text'][:200]}..."
            },
            "accessory": {
                "type": "button",
                "text": {"type": "plain_text", "text": "View"},
                "url": result.get('metadata', {}).get('url', '#'),
                "action_id": f"view_result_{i}"
            }
        })

    say(blocks=blocks)

@app.event("message")
def handle_dm(event, say):
    """Handle direct messages."""
    if event.get("channel_type") == "im":
        query = event["text"]

        # Show typing indicator
        say("_Searching..._")

        # Perform search
        results = search_engine.search(query, top_k=3)

        # Format response
        response = "*Here's what I found:*\n\n"
        for i, result in enumerate(results, 1):
            response += f"{i}. {result['text'][:200]}...\n"
            if 'url' in result.get('metadata', {}):
                response += f"   <{result['metadata']['url']}|Read more>\n"
            response += "\n"

        say(response)

if __name__ == "__main__":
    # Start the bot
    handler = SocketModeHandler(app, os.environ.get("SLACK_APP_TOKEN"))
    handler.start()
```

### Discord Bot

```python
import discord
from discord.ext import commands
import asyncio

# Initialize bot
intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix="!", intents=intents)

@bot.event
async def on_ready():
    """Bot is ready."""
    print(f"{bot.user} has connected to Discord!")

@bot.command(name="search")
async def search_command(ctx, *, query: str):
    """Search command: !search <query>"""
    async with ctx.typing():
        # Perform search
        results = search_engine.search(query, top_k=5)

        # Create embed
        embed = discord.Embed(
            title=f"Search Results: {query}",
            color=discord.Color.blue()
        )

        for i, result in enumerate(results, 1):
            embed.add_field(
                name=f"{i}. {result.get('metadata', {}).get('title', 'Result')}",
                value=f"{result['text'][:100]}...\nScore: {result['score']:.2f}",
                inline=False
            )

        await ctx.send(embed=embed)

@bot.command(name="ask")
async def ask_command(ctx, *, question: str):
    """Ask a question with AI response: !ask <question>"""
    async with ctx.typing():
        # Perform search
        results = search_engine.search(question, top_k=3)

        # Generate AI response
        context = "\n\n".join([r['text'] for r in results])

        response = llm_client.chat.completions.create(
            model="gpt-4",
            messages=[
                {"role": "system", "content": f"Answer based on: {context}"},
                {"role": "user", "content": question}
            ],
            max_tokens=300
        )

        answer = response.choices[0].message.content

        # Create embed
        embed = discord.Embed(
            title="Answer",
            description=answer,
            color=discord.Color.green()
        )

        embed.set_footer(text=f"Based on {len(results)} sources")

        await ctx.send(embed=embed)

@bot.event
async def on_message(message):
    """Handle all messages."""
    if message.author == bot.user:
        return

    # Check if bot is mentioned
    if bot.user.mentioned_in(message):
        query = message.content.replace(f"<@{bot.user.id}>", "").strip()

        async with message.channel.typing():
            results = search_engine.search(query, top_k=3)

            response = f"**Search results:**\n\n"
            for i, result in enumerate(results, 1):
                response += f"{i}. {result['text'][:150]}...\n\n"

            await message.channel.send(response[:2000])  # Discord char limit

    await bot.process_commands(message)

# Run bot
bot.run("YOUR_DISCORD_TOKEN")
```

## Complete Chatbot Examples

### Full-Featured Chat Search Bot

```python
import asyncio
from dataclasses import dataclass, field
from typing import Dict, List, Optional
from datetime import datetime
import uuid

@dataclass
class ConversationSession:
    """Represents a conversation session."""
    session_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    messages: List[Message] = field(default_factory=list)
    created_at: datetime = field(default_factory=datetime.now)
    last_activity: datetime = field(default_factory=datetime.now)
    metadata: Dict = field(default_factory=dict)

class AdvancedChatSearchBot:
    """Production-ready chat search bot."""

    def __init__(
        self,
        search_engine,
        llm_client,
        embedding_model,
        session_timeout: int = 3600
    ):
        self.search_engine = search_engine
        self.llm_client = llm_client
        self.embedding_model = embedding_model
        self.session_timeout = session_timeout
        self.sessions: Dict[str, ConversationSession] = {}

    async def process_query(
        self,
        user_id: str,
        query: str,
        stream: bool = True
    ):
        """Process user query with full context."""
        # Get or create session
        session = self._get_or_create_session(user_id)

        # Add user message
        user_msg = Message(
            role="user",
            content=query,
            timestamp=datetime.now()
        )
        session.messages.append(user_msg)

        # Analyze query
        intent, confidence = self._classify_intent(query)
        session.metadata['last_intent'] = intent.value

        # Reformulate with context
        search_query = await self._reformulate_query(query, session)

        # Perform search
        search_results = self.search_engine.search(
            query=search_query,
            top_k=5
        )

        # Generate response
        if stream:
            async for chunk in self._stream_response(
                query,
                search_results,
                session
            ):
                yield chunk
        else:
            response = await self._generate_response(
                query,
                search_results,
                session
            )
            yield response

        # Update session
        session.last_activity = datetime.now()

    def _get_or_create_session(self, user_id: str) -> ConversationSession:
        """Get existing or create new conversation session."""
        # Clean up expired sessions
        self._cleanup_expired_sessions()

        if user_id not in self.sessions:
            self.sessions[user_id] = ConversationSession()

        return self.sessions[user_id]

    def _cleanup_expired_sessions(self):
        """Remove expired sessions."""
        now = datetime.now()
        expired = [
            user_id
            for user_id, session in self.sessions.items()
            if (now - session.last_activity).seconds > self.session_timeout
        ]
        for user_id in expired:
            del self.sessions[user_id]

    def _classify_intent(self, query: str) -> tuple:
        """Classify user intent."""
        classifier = IntentClassifier()
        return classifier.classify(query)

    async def _reformulate_query(
        self,
        query: str,
        session: ConversationSession
    ) -> str:
        """Reformulate query with conversation context."""
        if len(session.messages) <= 1:
            return query

        # Use LLM to reformulate
        recent_messages = session.messages[-5:]
        context = "\n".join([
            f"{m.role}: {m.content}" for m in recent_messages[:-1]
        ])

        prompt = f"""Context:
{context}

Current query: {query}

Reformulate the current query to be standalone and search-optimized.
Return only the reformulated query."""

        response = await asyncio.to_thread(
            self.llm_client.chat.completions.create,
            model="gpt-3.5-turbo",
            messages=[{"role": "user", "content": prompt}],
            max_tokens=100
        )

        return response.choices[0].message.content.strip()

    async def _stream_response(
        self,
        query: str,
        search_results: List[Dict],
        session: ConversationSession
    ):
        """Stream AI response."""
        context = self._format_search_context(search_results)

        messages = [
            {
                "role": "system",
                "content": f"""You are a helpful search assistant.

SEARCH RESULTS:
{context}

Instructions:
- Answer based on the search results
- Cite sources using [1], [2], etc.
- Be conversational and maintain context
- If results don't answer the question, say so"""
            }
        ]

        # Add conversation history
        for msg in session.messages[-5:]:
            messages.append({
                "role": msg.role,
                "content": msg.content
            })

        # Stream response
        stream = self.llm_client.chat.completions.create(
            model="gpt-4",
            messages=messages,
            stream=True,
            max_tokens=500,
            temperature=0.7
        )

        full_response = ""
        for chunk in stream:
            if chunk.choices[0].delta.content:
                content = chunk.choices[0].delta.content
                full_response += content
                yield content

        # Save assistant message
        session.messages.append(Message(
            role="assistant",
            content=full_response,
            timestamp=datetime.now(),
            metadata={"sources": search_results}
        ))

    async def _generate_response(
        self,
        query: str,
        search_results: List[Dict],
        session: ConversationSession
    ) -> str:
        """Generate non-streaming response."""
        full_response = ""
        async for chunk in self._stream_response(query, search_results, session):
            full_response += chunk
        return full_response

    def _format_search_context(self, results: List[Dict]) -> str:
        """Format search results for LLM."""
        formatted = []
        for i, result in enumerate(results, 1):
            formatted.append(
                f"[{i}] {result['text']}\n"
                f"Source: {result.get('metadata', {}).get('source', 'Unknown')}\n"
                f"Relevance: {result['score']:.2f}"
            )
        return "\n\n".join(formatted)

    def get_session_history(self, user_id: str) -> Optional[List[Message]]:
        """Get conversation history for a user."""
        session = self.sessions.get(user_id)
        return session.messages if session else None

    def clear_session(self, user_id: str):
        """Clear conversation session."""
        if user_id in self.sessions:
            del self.sessions[user_id]
```

### FastAPI Web Chat Interface

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from fastapi.staticfiles import StaticFiles
from fastapi.responses import HTMLResponse
import json

app = FastAPI()

# Initialize bot
chat_bot = AdvancedChatSearchBot(
    search_engine=search_engine,
    llm_client=llm_client,
    embedding_model=embedding_model
)

# WebSocket endpoint
@app.websocket("/ws/chat/{user_id}")
async def websocket_chat(websocket: WebSocket, user_id: str):
    """WebSocket endpoint for real-time chat."""
    await websocket.accept()

    try:
        while True:
            # Receive message
            data = await websocket.receive_text()
            message = json.loads(data)

            query = message.get("query")

            # Send typing indicator
            await websocket.send_json({"type": "typing", "is_typing": True})

            # Stream response
            response_text = ""
            async for chunk in chat_bot.process_query(user_id, query, stream=True):
                response_text += chunk
                await websocket.send_json({
                    "type": "chunk",
                    "content": chunk
                })

            # Send completion
            await websocket.send_json({
                "type": "complete",
                "full_response": response_text
            })

    except WebSocketDisconnect:
        print(f"User {user_id} disconnected")

# HTML interface
@app.get("/", response_class=HTMLResponse)
async def get_chat_interface():
    """Serve chat interface."""
    html = """
    <!DOCTYPE html>
    <html>
    <head>
        <title>AI Chat Search</title>
        <style>
            body {
                font-family: Arial, sans-serif;
                max-width: 800px;
                margin: 0 auto;
                padding: 20px;
            }
            #chat-container {
                height: 500px;
                overflow-y: auto;
                border: 1px solid #ccc;
                padding: 20px;
                margin-bottom: 20px;
                border-radius: 8px;
            }
            .message {
                margin-bottom: 15px;
                padding: 10px;
                border-radius: 8px;
            }
            .user-message {
                background-color: #007bff;
                color: white;
                text-align: right;
            }
            .assistant-message {
                background-color: #f1f1f1;
                color: black;
            }
            #input-container {
                display: flex;
                gap: 10px;
            }
            #message-input {
                flex: 1;
                padding: 10px;
                border: 1px solid #ccc;
                border-radius: 4px;
            }
            #send-button {
                padding: 10px 20px;
                background-color: #007bff;
                color: white;
                border: none;
                border-radius: 4px;
                cursor: pointer;
            }
        </style>
    </head>
    <body>
        <h1>AI Chat Search</h1>
        <div id="chat-container"></div>
        <div id="input-container">
            <input type="text" id="message-input" placeholder="Ask a question...">
            <button id="send-button">Send</button>
        </div>

        <script>
            const userId = 'user_' + Math.random().toString(36).substr(2, 9);
            const ws = new WebSocket(`ws://localhost:8000/ws/chat/${userId}`);
            const chatContainer = document.getElementById('chat-container');
            const messageInput = document.getElementById('message-input');
            const sendButton = document.getElementById('send-button');

            let currentAssistantMessage = null;

            function addMessage(content, isUser) {
                const messageDiv = document.createElement('div');
                messageDiv.className = `message ${isUser ? 'user-message' : 'assistant-message'}`;
                messageDiv.textContent = content;
                chatContainer.appendChild(messageDiv);
                chatContainer.scrollTop = chatContainer.scrollHeight;
                return messageDiv;
            }

            function sendMessage() {
                const query = messageInput.value.trim();
                if (!query) return;

                addMessage(query, true);
                messageInput.value = '';

                ws.send(JSON.stringify({ query: query }));
            }

            ws.onmessage = (event) => {
                const data = JSON.parse(event.data);

                if (data.type === 'typing') {
                    if (data.is_typing && !currentAssistantMessage) {
                        currentAssistantMessage = addMessage('', false);
                    }
                } else if (data.type === 'chunk') {
                    if (currentAssistantMessage) {
                        currentAssistantMessage.textContent += data.content;
                        chatContainer.scrollTop = chatContainer.scrollHeight;
                    }
                } else if (data.type === 'complete') {
                    currentAssistantMessage = null;
                }
            };

            sendButton.addEventListener('click', sendMessage);
            messageInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') sendMessage();
            });
        </script>
    </body>
    </html>
    """
    return html

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

## Best Practices

### 1. Context Management

- Keep conversation history manageable (5-10 messages)
- Implement session timeouts
- Store user preferences
- Handle context switching gracefully

### 2. Response Quality

- Always cite sources
- Acknowledge when information is not available
- Maintain conversational tone
- Handle ambiguous queries

### 3. Performance Optimization

- Cache frequent queries
- Implement request throttling
- Use async/await for concurrent operations
- Optimize search index for speed

### 4. User Experience

- Show typing indicators
- Stream long responses
- Provide quick replies/suggestions
- Handle errors gracefully

### 5. Security

- Validate and sanitize inputs
- Implement rate limiting
- Use authentication
- Monitor for abuse
- Protect sensitive data

### 6. Monitoring

- Track conversation quality metrics
- Monitor API usage and costs
- Log errors and edge cases
- Collect user feedback

---

**Next Steps:**
- [Content Enrichment](./content-enrichment.md) - Enhance content with AI
- [Semantic Search](./semantic-search.md) - Vector-based search fundamentals
