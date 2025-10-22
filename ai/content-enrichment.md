# Content Enrichment with AI

Automatically enhance your content using machine learning for categorization, tagging, summarization, language detection, and sentiment analysis.

## Table of Contents

- [Overview](#overview)
- [Automatic Categorization](#automatic-categorization)
- [Auto-Tag Generation](#auto-tag-generation)
- [Content Summarization](#content-summarization)
- [Language Detection](#language-detection)
- [Sentiment Analysis](#sentiment-analysis)
- [Complete Pipeline Examples](#complete-pipeline-examples)
- [Best Practices](#best-practices)

## Overview

Content enrichment uses AI/ML to automatically extract insights and metadata from your content, improving searchability, organization, and user experience.

### Key Benefits

- **Automated Metadata**: Generate tags, categories, and descriptions automatically
- **Improved Search**: Enhanced content discovery through better metadata
- **Content Understanding**: Extract key insights, topics, and sentiments
- **Scalability**: Process thousands of documents efficiently
- **Consistency**: Uniform categorization across all content

## Automatic Categorization

### Zero-Shot Classification

Classify content into categories without training data using modern LLMs.

```python
from openai import OpenAI
from typing import List, Dict
import json

class ZeroShotCategorizer:
    """Categorize content using zero-shot classification."""

    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)

    def categorize(
        self,
        text: str,
        categories: List[str],
        multi_label: bool = False
    ) -> Dict:
        """
        Categorize text into predefined categories.

        Args:
            text: Content to categorize
            categories: List of possible categories
            multi_label: If True, assign multiple categories

        Returns:
            Dictionary with category predictions and confidence scores
        """
        categories_str = ", ".join(categories)

        prompt = f"""Categorize the following text into one or more of these categories: {categories_str}

Text: {text[:1000]}

Analyze the text and respond in JSON format:
{{
    "primary_category": "most relevant category",
    "all_categories": ["category1", "category2"],
    "confidence_scores": {{"category1": 0.9, "category2": 0.7}},
    "reasoning": "brief explanation"
}}

{"Select all applicable categories." if multi_label else "Select only the most relevant category."}
"""

        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}],
            temperature=0.3,
            response_format={"type": "json_object"}
        )

        result = json.loads(response.choices[0].message.content)

        if not multi_label:
            result["all_categories"] = [result["primary_category"]]

        return result

# Usage
categorizer = ZeroShotCategorizer(api_key="sk-...")

categories = [
    "Technology",
    "Business",
    "Science",
    "Politics",
    "Sports",
    "Entertainment"
]

text = """
OpenAI has released a new version of GPT-4 with enhanced capabilities
in mathematical reasoning and code generation. The model demonstrates
significant improvements over its predecessor.
"""

result = categorizer.categorize(text, categories, multi_label=True)
print(f"Primary: {result['primary_category']}")
print(f"All: {result['all_categories']}")
print(f"Scores: {result['confidence_scores']}")
```

### Hierarchical Classification

Classify content into hierarchical category structures.

```python
class HierarchicalCategorizer:
    """Categorize content in hierarchical category trees."""

    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)

    def categorize_hierarchical(
        self,
        text: str,
        category_tree: Dict
    ) -> List[str]:
        """
        Categorize into hierarchical categories.

        Args:
            text: Content to categorize
            category_tree: Hierarchical category structure
                {
                    "Technology": ["AI", "Hardware", "Software"],
                    "Business": ["Finance", "Marketing", "Sales"]
                }

        Returns:
            List of category paths like ["Technology", "AI"]
        """
        # First, determine top-level category
        top_categories = list(category_tree.keys())
        top_result = self._classify_level(text, top_categories)

        # Then, determine sub-category
        top_category = top_result["primary_category"]
        if top_category in category_tree and category_tree[top_category]:
            sub_categories = category_tree[top_category]
            sub_result = self._classify_level(text, sub_categories)
            return [top_category, sub_result["primary_category"]]

        return [top_category]

    def _classify_level(self, text: str, categories: List[str]) -> Dict:
        """Classify at a single hierarchy level."""
        categorizer = ZeroShotCategorizer(self.client.api_key)
        return categorizer.categorize(text, categories, multi_label=False)

# Usage
hierarchical = HierarchicalCategorizer(api_key="sk-...")

category_tree = {
    "Technology": ["AI/ML", "Cloud Computing", "Cybersecurity", "Hardware"],
    "Business": ["Marketing", "Finance", "HR", "Operations"],
    "Science": ["Physics", "Biology", "Chemistry", "Astronomy"]
}

text = "New breakthrough in quantum computing enables faster calculations"
path = hierarchical.categorize_hierarchical(text, category_tree)
print(f"Category path: {' > '.join(path)}")  # Technology > Quantum Computing
```

### Fine-Tuned Classification

Train custom models for domain-specific categorization.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.pipeline import Pipeline
import joblib

class CustomCategoryClassifier:
    """Train custom classifier for specific categories."""

    def __init__(self):
        self.pipeline = Pipeline([
            ('tfidf', TfidfVectorizer(max_features=5000, ngram_range=(1, 2))),
            ('clf', MultinomialNB())
        ])
        self.categories = None

    def train(self, texts: List[str], labels: List[str]):
        """Train classifier on labeled data."""
        self.categories = list(set(labels))
        self.pipeline.fit(texts, labels)

    def predict(self, text: str) -> Dict:
        """Predict category for new text."""
        prediction = self.pipeline.predict([text])[0]
        probabilities = self.pipeline.predict_proba([text])[0]

        category_probs = {
            cat: float(prob)
            for cat, prob in zip(self.categories, probabilities)
        }

        return {
            "category": prediction,
            "confidence": float(max(probabilities)),
            "all_scores": category_probs
        }

    def save(self, filepath: str):
        """Save trained model."""
        joblib.dump({
            'pipeline': self.pipeline,
            'categories': self.categories
        }, filepath)

    def load(self, filepath: str):
        """Load trained model."""
        data = joblib.load(filepath)
        self.pipeline = data['pipeline']
        self.categories = data['categories']

# Training example
classifier = CustomCategoryClassifier()

# Training data
training_texts = [
    "Python tutorial for beginners",
    "Machine learning with scikit-learn",
    "Stock market analysis",
    "Financial planning tips",
    # ... more examples
]

training_labels = [
    "Programming",
    "Programming",
    "Finance",
    "Finance",
    # ... corresponding labels
]

classifier.train(training_texts, training_labels)

# Prediction
result = classifier.predict("Introduction to deep learning")
print(result)

# Save model
classifier.save("category_classifier.joblib")
```

### Using Transformer Models

Use Hugging Face transformers for state-of-the-art classification.

```python
from transformers import pipeline
import torch

class TransformerCategorizer:
    """Use transformer models for categorization."""

    def __init__(self, model_name: str = "facebook/bart-large-mnli"):
        self.classifier = pipeline(
            "zero-shot-classification",
            model=model_name,
            device=0 if torch.cuda.is_available() else -1
        )

    def categorize(
        self,
        text: str,
        candidate_labels: List[str],
        multi_label: bool = False
    ) -> Dict:
        """Categorize using zero-shot classification."""
        result = self.classifier(
            text,
            candidate_labels,
            multi_label=multi_label
        )

        return {
            "primary_category": result["labels"][0],
            "all_categories": result["labels"],
            "confidence_scores": {
                label: score
                for label, score in zip(result["labels"], result["scores"])
            }
        }

# Usage
categorizer = TransformerCategorizer()

categories = ["technology", "sports", "politics", "entertainment"]
text = "Apple announces new iPhone with advanced AI capabilities"

result = categorizer.categorize(text, categories)
print(result)
```

## Auto-Tag Generation

### Keyword Extraction

Extract relevant keywords as tags.

```python
from keybert import KeyBERT
from sklearn.feature_extraction.text import CountVectorizer
import yake

class KeywordTagger:
    """Extract keywords as tags using multiple methods."""

    def __init__(self):
        self.keybert = KeyBERT()
        self.yake = yake.KeywordExtractor(
            lan="en",
            n=3,  # max n-gram size
            dedupLim=0.9,
            top=20
        )

    def extract_keybert(
        self,
        text: str,
        top_n: int = 10,
        use_mmr: bool = True
    ) -> List[tuple]:
        """
        Extract keywords using KeyBERT.

        Args:
            text: Input text
            top_n: Number of keywords to extract
            use_mmr: Use Maximal Marginal Relevance for diversity

        Returns:
            List of (keyword, score) tuples
        """
        if use_mmr:
            keywords = self.keybert.extract_keywords(
                text,
                keyphrase_ngram_range=(1, 3),
                stop_words='english',
                use_mmr=True,
                diversity=0.7,
                top_n=top_n
            )
        else:
            keywords = self.keybert.extract_keywords(
                text,
                keyphrase_ngram_range=(1, 3),
                stop_words='english',
                top_n=top_n
            )

        return keywords

    def extract_yake(self, text: str, top_n: int = 10) -> List[tuple]:
        """Extract keywords using YAKE algorithm."""
        keywords = self.yake.extract_keywords(text)
        return keywords[:top_n]

    def extract_combined(
        self,
        text: str,
        top_n: int = 10
    ) -> List[str]:
        """Combine multiple methods for robust extraction."""
        # Get keywords from both methods
        keybert_kw = self.extract_keybert(text, top_n=top_n * 2)
        yake_kw = self.extract_yake(text, top_n=top_n * 2)

        # Combine and score
        keyword_scores = {}

        for kw, score in keybert_kw:
            keyword_scores[kw] = keyword_scores.get(kw, 0) + score

        for kw, score in yake_kw:
            # YAKE scores are lower = better, so invert
            keyword_scores[kw] = keyword_scores.get(kw, 0) + (1 - score)

        # Sort by combined score
        sorted_keywords = sorted(
            keyword_scores.items(),
            key=lambda x: x[1],
            reverse=True
        )

        return [kw for kw, score in sorted_keywords[:top_n]]

# Usage
tagger = KeywordTagger()

text = """
Artificial intelligence and machine learning are transforming industries.
Deep learning models can now process natural language with remarkable accuracy.
Neural networks are being used in computer vision, speech recognition, and more.
"""

# KeyBERT method
keybert_tags = tagger.extract_keybert(text, top_n=5)
print("KeyBERT tags:", keybert_tags)

# YAKE method
yake_tags = tagger.extract_yake(text, top_n=5)
print("YAKE tags:", yake_tags)

# Combined approach
combined_tags = tagger.extract_combined(text, top_n=5)
print("Combined tags:", combined_tags)
```

### LLM-Based Tag Generation

Use LLMs to generate contextual, high-quality tags.

```python
class LLMTagger:
    """Generate tags using language models."""

    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)

    def generate_tags(
        self,
        text: str,
        num_tags: int = 10,
        tag_type: str = "general"
    ) -> Dict:
        """
        Generate tags using GPT.

        Args:
            text: Content to tag
            num_tags: Number of tags to generate
            tag_type: Type of tags - "general", "technical", "topical"

        Returns:
            Dictionary with tags and metadata
        """
        type_instructions = {
            "general": "broad, general-purpose tags suitable for all audiences",
            "technical": "technical, domain-specific tags for expert audiences",
            "topical": "topic and theme-based tags focusing on main subjects"
        }

        prompt = f"""Analyze this text and generate {num_tags} relevant {tag_type} tags.

Text: {text[:2000]}

Requirements:
- Generate {type_instructions[tag_type]}
- Tags should be 1-3 words each
- Include both specific and broad tags
- Make tags useful for search and categorization

Return as JSON:
{{
    "tags": ["tag1", "tag2", ...],
    "primary_topics": ["main topic 1", "main topic 2"],
    "tag_explanations": {{"tag1": "why this tag is relevant"}}
}}
"""

        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}],
            temperature=0.5,
            response_format={"type": "json_object"}
        )

        return json.loads(response.choices[0].message.content)

    def generate_hierarchical_tags(self, text: str) -> Dict:
        """Generate tags with hierarchical structure."""
        prompt = f"""Analyze this text and create a hierarchical tag structure.

Text: {text[:2000]}

Create tags at three levels:
1. Broad categories (2-3 tags)
2. Mid-level topics (3-5 tags)
3. Specific keywords (5-10 tags)

Return as JSON:
{{
    "broad": ["category1", "category2"],
    "mid": ["topic1", "topic2", "topic3"],
    "specific": ["keyword1", "keyword2", ...]
}}
"""

        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}],
            temperature=0.5,
            response_format={"type": "json_object"}
        )

        return json.loads(response.choices[0].message.content)

# Usage
llm_tagger = LLMTagger(api_key="sk-...")

text = """
Quantum computing represents a paradigm shift in computational power.
By leveraging quantum mechanics principles like superposition and entanglement,
quantum computers can solve certain problems exponentially faster than classical computers.
"""

# General tags
general_tags = llm_tagger.generate_tags(text, num_tags=8, tag_type="general")
print("General tags:", general_tags["tags"])

# Technical tags
technical_tags = llm_tagger.generate_tags(text, num_tags=8, tag_type="technical")
print("Technical tags:", technical_tags["tags"])

# Hierarchical tags
hierarchical = llm_tagger.generate_hierarchical_tags(text)
print("Hierarchical tags:", hierarchical)
```

## Content Summarization

### Extractive Summarization

Select key sentences from the original text.

```python
from sumy.parsers.plaintext import PlaintextParser
from sumy.nlp.tokenizers import Tokenizer
from sumy.summarizers.lsa import LsaSummarizer
from sumy.summarizers.luhn import LuhnSummarizer
from sumy.summarizers.text_rank import TextRankSummarizer
import nltk

nltk.download('punkt', quiet=True)

class ExtractiveSummarizer:
    """Extract key sentences for summarization."""

    def __init__(self, language: str = "english"):
        self.language = language
        self.tokenizer = Tokenizer(language)

    def summarize_lsa(
        self,
        text: str,
        sentences_count: int = 3
    ) -> str:
        """Summarize using LSA (Latent Semantic Analysis)."""
        parser = PlaintextParser.from_string(text, self.tokenizer)
        summarizer = LsaSummarizer()
        summary = summarizer(parser.document, sentences_count)

        return " ".join([str(sentence) for sentence in summary])

    def summarize_textrank(
        self,
        text: str,
        sentences_count: int = 3
    ) -> str:
        """Summarize using TextRank algorithm."""
        parser = PlaintextParser.from_string(text, self.tokenizer)
        summarizer = TextRankSummarizer()
        summary = summarizer(parser.document, sentences_count)

        return " ".join([str(sentence) for sentence in summary])

    def summarize_luhn(
        self,
        text: str,
        sentences_count: int = 3
    ) -> str:
        """Summarize using Luhn algorithm."""
        parser = PlaintextParser.from_string(text, self.tokenizer)
        summarizer = LuhnSummarizer()
        summary = summarizer(parser.document, sentences_count)

        return " ".join([str(sentence) for sentence in summary])

# Usage
summarizer = ExtractiveSummarizer()

long_text = """
Artificial intelligence has made remarkable progress in recent years.
Machine learning models can now perform tasks that were once thought to require human intelligence.
Deep learning, a subset of machine learning, uses neural networks with multiple layers.
These networks can learn hierarchical representations of data.
Computer vision systems can now recognize objects with superhuman accuracy.
Natural language processing has enabled machines to understand and generate human language.
AI is being applied in healthcare, finance, transportation, and many other domains.
However, concerns about AI ethics and safety are increasingly important.
"""

print("LSA Summary:", summarizer.summarize_lsa(long_text, sentences_count=2))
print("\nTextRank Summary:", summarizer.summarize_textrank(long_text, sentences_count=2))
```

### Abstractive Summarization

Generate new summaries using language models.

```python
from transformers import pipeline

class AbstractiveSummarizer:
    """Generate abstractive summaries using transformers."""

    def __init__(self, model_name: str = "facebook/bart-large-cnn"):
        self.summarizer = pipeline(
            "summarization",
            model=model_name,
            device=0 if torch.cuda.is_available() else -1
        )

    def summarize(
        self,
        text: str,
        max_length: int = 130,
        min_length: int = 30,
        do_sample: bool = False
    ) -> str:
        """Generate abstractive summary."""
        # Split into chunks if text is too long
        max_chunk_length = 1024
        if len(text) > max_chunk_length:
            chunks = self._chunk_text(text, max_chunk_length)
            summaries = []

            for chunk in chunks:
                summary = self.summarizer(
                    chunk,
                    max_length=max_length,
                    min_length=min_length,
                    do_sample=do_sample
                )
                summaries.append(summary[0]['summary_text'])

            # If we have multiple chunk summaries, summarize them again
            if len(summaries) > 1:
                combined = " ".join(summaries)
                final_summary = self.summarizer(
                    combined,
                    max_length=max_length,
                    min_length=min_length,
                    do_sample=do_sample
                )
                return final_summary[0]['summary_text']

            return summaries[0]

        else:
            summary = self.summarizer(
                text,
                max_length=max_length,
                min_length=min_length,
                do_sample=do_sample
            )
            return summary[0]['summary_text']

    def _chunk_text(self, text: str, max_length: int) -> List[str]:
        """Split text into chunks."""
        words = text.split()
        chunks = []
        current_chunk = []
        current_length = 0

        for word in words:
            if current_length + len(word) + 1 > max_length:
                chunks.append(" ".join(current_chunk))
                current_chunk = [word]
                current_length = len(word)
            else:
                current_chunk.append(word)
                current_length += len(word) + 1

        if current_chunk:
            chunks.append(" ".join(current_chunk))

        return chunks

# Usage
abstractive = AbstractiveSummarizer()

text = """
Climate change represents one of the most pressing challenges facing humanity today.
Rising global temperatures are causing polar ice caps to melt, leading to rising sea levels
and threatening coastal communities worldwide. Extreme weather events are becoming more
frequent and severe, causing billions in damage and countless casualties. Scientists
emphasize the need for immediate action to reduce greenhouse gas emissions and transition
to renewable energy sources. While progress has been made in some areas, many nations
continue to rely heavily on fossil fuels. The Paris Agreement aims to limit global
warming to well below 2 degrees Celsius, but achieving this goal requires unprecedented
international cooperation and commitment.
"""

summary = abstractive.summarize(text, max_length=100, min_length=30)
print("Summary:", summary)
```

### LLM-Based Summarization

Use GPT models for high-quality, customizable summaries.

```python
class LLMSummarizer:
    """Summarize using GPT models with custom instructions."""

    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)

    def summarize(
        self,
        text: str,
        style: str = "concise",
        length: str = "short",
        audience: str = "general"
    ) -> Dict:
        """
        Generate summary with customizable parameters.

        Args:
            text: Text to summarize
            style: "concise", "detailed", "bullet-points", "narrative"
            length: "short" (1-2 sentences), "medium" (paragraph), "long" (multiple paragraphs)
            audience: "general", "technical", "executive"

        Returns:
            Dictionary with summary and metadata
        """
        style_instructions = {
            "concise": "Create a concise summary in 1-2 sentences.",
            "detailed": "Create a detailed summary covering all key points.",
            "bullet-points": "Create a bullet-point summary of main points.",
            "narrative": "Create a narrative summary that tells the story."
        }

        length_specs = {
            "short": "1-2 sentences",
            "medium": "1 paragraph (3-5 sentences)",
            "long": "2-3 paragraphs"
        }

        audience_specs = {
            "general": "for a general audience with no specialized knowledge",
            "technical": "for a technical audience with domain expertise",
            "executive": "for executives focusing on high-level insights and implications"
        }

        prompt = f"""Summarize the following text.

Text:
{text}

Requirements:
- Style: {style_instructions[style]}
- Length: {length_specs[length]}
- Audience: {audience_specs[audience]}

Return as JSON:
{{
    "summary": "the summary text",
    "key_points": ["point 1", "point 2", ...],
    "word_count": number,
    "main_topic": "primary topic"
}}
"""

        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}],
            temperature=0.5,
            response_format={"type": "json_object"}
        )

        return json.loads(response.choices[0].message.content)

    def multi_length_summary(self, text: str) -> Dict:
        """Generate summaries at multiple lengths."""
        return {
            "headline": self.summarize(text, style="concise", length="short")["summary"],
            "abstract": self.summarize(text, style="concise", length="medium")["summary"],
            "detailed": self.summarize(text, style="detailed", length="long")["summary"],
            "bullets": self.summarize(text, style="bullet-points", length="medium")["summary"]
        }

# Usage
llm_summarizer = LLMSummarizer(api_key="sk-...")

text = """[Long article text here]"""

# Custom summary
summary = llm_summarizer.summarize(
    text,
    style="concise",
    length="short",
    audience="executive"
)
print("Executive summary:", summary["summary"])
print("Key points:", summary["key_points"])

# Multiple lengths
multi = llm_summarizer.multi_length_summary(text)
print("Headline:", multi["headline"])
print("Abstract:", multi["abstract"])
```

## Language Detection

### Fast Language Detection

```python
from langdetect import detect, detect_langs, DetectorFactory
from langdetect.lang_detect_exception import LangDetectException

# Set seed for reproducibility
DetectorFactory.seed = 0

class LanguageDetector:
    """Detect language of text content."""

    # ISO 639-1 language codes to names
    LANGUAGE_NAMES = {
        'en': 'English', 'es': 'Spanish', 'fr': 'French', 'de': 'German',
        'it': 'Italian', 'pt': 'Portuguese', 'ru': 'Russian', 'ja': 'Japanese',
        'zh-cn': 'Chinese (Simplified)', 'zh-tw': 'Chinese (Traditional)',
        'ko': 'Korean', 'ar': 'Arabic', 'hi': 'Hindi', 'tr': 'Turkish',
        'nl': 'Dutch', 'sv': 'Swedish', 'pl': 'Polish', 'id': 'Indonesian',
        'th': 'Thai', 'vi': 'Vietnamese', 'he': 'Hebrew', 'cs': 'Czech',
        'da': 'Danish', 'fi': 'Finnish', 'no': 'Norwegian', 'ro': 'Romanian',
        'uk': 'Ukrainian', 'bg': 'Bulgarian', 'hr': 'Croatian', 'sk': 'Slovak',
        'sl': 'Slovenian', 'et': 'Estonian', 'lv': 'Latvian', 'lt': 'Lithuanian'
    }

    def detect_language(self, text: str) -> Dict:
        """
        Detect language of text.

        Returns:
            Dictionary with language code, name, and confidence
        """
        try:
            # Get most likely language
            lang_code = detect(text)

            # Get probabilities for all detected languages
            lang_probs = detect_langs(text)

            return {
                "language_code": lang_code,
                "language_name": self.LANGUAGE_NAMES.get(lang_code, lang_code),
                "confidence": lang_probs[0].prob,
                "all_detected": [
                    {
                        "code": lang.lang,
                        "name": self.LANGUAGE_NAMES.get(lang.lang, lang.lang),
                        "probability": lang.prob
                    }
                    for lang in lang_probs
                ]
            }
        except LangDetectException:
            return {
                "language_code": "unknown",
                "language_name": "Unknown",
                "confidence": 0.0,
                "all_detected": []
            }

    def is_language(self, text: str, expected_lang: str, threshold: float = 0.8) -> bool:
        """Check if text is in expected language with minimum confidence."""
        result = self.detect_language(text)
        return (
            result["language_code"] == expected_lang and
            result["confidence"] >= threshold
        )

# Usage
detector = LanguageDetector()

texts = {
    "en": "Hello, how are you today?",
    "es": "Hola, cómo estás hoy?",
    "fr": "Bonjour, comment allez-vous aujourd'hui?",
    "de": "Hallo, wie geht es dir heute?",
    "ja": "こんにちは、今日はお元気ですか？",
    "zh-cn": "你好，你今天怎么样？",
    "ar": "مرحبا، كيف حالك اليوم؟",
    "ru": "Привет, как дела сегодня?"
}

for lang, text in texts.items():
    result = detector.detect_language(text)
    print(f"{result['language_name']} ({result['language_code']}): "
          f"{result['confidence']:.2%} - \"{text}\"")
```

### Advanced Multilingual Detection

```python
import fasttext
import os

class AdvancedLanguageDetector:
    """Advanced language detection using FastText."""

    def __init__(self):
        # Download model if not exists
        model_path = "lid.176.bin"
        if not os.path.exists(model_path):
            import urllib.request
            print("Downloading language detection model...")
            urllib.request.urlretrieve(
                "https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.bin",
                model_path
            )

        self.model = fasttext.load_model(model_path)

    def detect_language(
        self,
        text: str,
        k: int = 5
    ) -> Dict:
        """
        Detect language with FastText.

        Args:
            text: Text to analyze
            k: Number of top predictions to return

        Returns:
            Detection results with confidence scores
        """
        # Clean text for fasttext
        text = text.replace('\n', ' ').strip()

        # Predict
        predictions = self.model.predict(text, k=k)

        languages = []
        for label, prob in zip(predictions[0], predictions[1]):
            # FastText returns labels like '__label__en'
            lang_code = label.replace('__label__', '')
            languages.append({
                "code": lang_code,
                "confidence": float(prob)
            })

        return {
            "primary_language": languages[0]["code"],
            "confidence": languages[0]["confidence"],
            "all_detected": languages
        }

    def detect_mixed_languages(self, text: str, threshold: float = 0.1) -> List[str]:
        """Detect if text contains multiple languages."""
        result = self.detect_language(text, k=5)

        mixed_langs = [
            lang["code"]
            for lang in result["all_detected"]
            if lang["confidence"] >= threshold
        ]

        return mixed_langs

# Usage
advanced_detector = AdvancedLanguageDetector()

text = "This is an English text with some French: Bonjour!"
result = advanced_detector.detect_language(text)
print(f"Primary: {result['primary_language']}, Confidence: {result['confidence']:.2%}")

# Detect mixed languages
mixed = advanced_detector.detect_mixed_languages(text)
print(f"Languages detected: {mixed}")
```

## Sentiment Analysis

### Basic Sentiment Analysis

```python
from transformers import pipeline
from typing import List

class SentimentAnalyzer:
    """Analyze sentiment of text content."""

    def __init__(self, model_name: str = "distilbert-base-uncased-finetuned-sst-2-english"):
        self.analyzer = pipeline(
            "sentiment-analysis",
            model=model_name,
            device=0 if torch.cuda.is_available() else -1
        )

    def analyze(self, text: str) -> Dict:
        """
        Analyze sentiment of text.

        Returns:
            Dictionary with sentiment label and score
        """
        result = self.analyzer(text[:512])[0]  # Model max length

        return {
            "sentiment": result["label"],  # POSITIVE or NEGATIVE
            "confidence": result["score"],
            "interpretation": self._interpret_sentiment(
                result["label"],
                result["score"]
            )
        }

    def analyze_batch(self, texts: List[str]) -> List[Dict]:
        """Analyze sentiment for multiple texts."""
        results = self.analyzer([t[:512] for t in texts])

        return [
            {
                "text": text,
                "sentiment": result["label"],
                "confidence": result["score"]
            }
            for text, result in zip(texts, results)
        ]

    def _interpret_sentiment(self, label: str, score: float) -> str:
        """Human-readable sentiment interpretation."""
        if score > 0.9:
            return f"Very {label.lower()}"
        elif score > 0.7:
            return f"Moderately {label.lower()}"
        else:
            return f"Slightly {label.lower()}"

# Usage
sentiment_analyzer = SentimentAnalyzer()

texts = [
    "I absolutely love this product! It's amazing!",
    "This is terrible. Very disappointed.",
    "It's okay, nothing special.",
    "Best purchase I've ever made!",
    "Waste of money. Do not recommend."
]

for text in texts:
    result = sentiment_analyzer.analyze(text)
    print(f"{result['sentiment']} ({result['confidence']:.2%}) - "
          f"{result['interpretation']}: \"{text}\"")
```

### Advanced Sentiment with Aspects

```python
class AspectBasedSentiment:
    """Analyze sentiment for specific aspects."""

    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)

    def analyze_aspects(self, text: str, domain: str = "general") -> Dict:
        """
        Analyze sentiment for different aspects.

        Args:
            text: Review or content to analyze
            domain: "product", "restaurant", "movie", "service", "general"

        Returns:
            Aspect-level sentiment analysis
        """
        domain_aspects = {
            "product": ["quality", "value", "usability", "design", "support"],
            "restaurant": ["food", "service", "ambiance", "value", "cleanliness"],
            "movie": ["plot", "acting", "cinematography", "soundtrack", "pacing"],
            "service": ["responsiveness", "professionalism", "quality", "value"],
            "general": ["overall"]
        }

        aspects = domain_aspects.get(domain, domain_aspects["general"])

        prompt = f"""Analyze the sentiment for each aspect in this text:

Text: {text}

Aspects to analyze: {', '.join(aspects)}

For each aspect found in the text, provide:
1. Sentiment (positive, negative, neutral)
2. Score (-1 to 1)
3. Supporting quote from text

Return as JSON:
{{
    "overall_sentiment": "positive/negative/neutral",
    "overall_score": 0.7,
    "aspects": {{
        "aspect_name": {{
            "sentiment": "positive",
            "score": 0.8,
            "quote": "relevant text snippet"
        }}
    }},
    "summary": "brief summary of sentiment analysis"
}}
"""

        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}],
            temperature=0.3,
            response_format={"type": "json_object"}
        )

        return json.loads(response.choices[0].message.content)

# Usage
aspect_analyzer = AspectBasedSentiment(api_key="sk-...")

review = """
The food at this restaurant was absolutely delicious, especially the pasta.
However, the service was quite slow and the staff seemed disorganized.
The ambiance was nice and the prices were reasonable.
"""

result = aspect_analyzer.analyze_aspects(review, domain="restaurant")
print(f"Overall: {result['overall_sentiment']} ({result['overall_score']})")
print("\nAspect Analysis:")
for aspect, details in result['aspects'].items():
    print(f"  {aspect}: {details['sentiment']} ({details['score']})")
    print(f"    Quote: \"{details['quote']}\"")
```

### Emotion Detection

```python
class EmotionAnalyzer:
    """Detect specific emotions in text."""

    def __init__(self):
        self.analyzer = pipeline(
            "text-classification",
            model="j-hartmann/emotion-english-distilroberta-base",
            device=0 if torch.cuda.is_available() else -1,
            return_all_scores=True
        )

    def analyze_emotions(self, text: str) -> Dict:
        """
        Detect emotions in text.

        Emotions: anger, disgust, fear, joy, neutral, sadness, surprise
        """
        results = self.analyzer(text[:512])[0]

        emotion_scores = {
            result["label"]: result["score"]
            for result in results
        }

        # Get dominant emotion
        dominant = max(emotion_scores.items(), key=lambda x: x[1])

        return {
            "dominant_emotion": dominant[0],
            "confidence": dominant[1],
            "all_emotions": emotion_scores,
            "interpretation": self._interpret_emotions(emotion_scores)
        }

    def _interpret_emotions(self, scores: Dict[str, float]) -> str:
        """Create human-readable interpretation."""
        # Get top 3 emotions
        top_emotions = sorted(
            scores.items(),
            key=lambda x: x[1],
            reverse=True
        )[:3]

        interpretations = []
        for emotion, score in top_emotions:
            if score > 0.3:
                interpretations.append(f"{emotion} ({score:.0%})")

        return ", ".join(interpretations)

# Usage
emotion_analyzer = EmotionAnalyzer()

texts = [
    "I'm so excited about this opportunity!",
    "This makes me really angry and frustrated.",
    "I'm worried about the future.",
    "This is such a pleasant surprise!"
]

for text in texts:
    result = emotion_analyzer.analyze_emotions(text)
    print(f"\"{text}\"")
    print(f"Dominant: {result['dominant_emotion']} ({result['confidence']:.2%})")
    print(f"All emotions: {result['interpretation']}\n")
```

## Complete Pipeline Examples

### Full Content Enrichment Pipeline

```python
from dataclasses import dataclass
from typing import Optional
import json

@dataclass
class EnrichedContent:
    """Enriched content with all metadata."""
    original_text: str
    categories: List[str]
    tags: List[str]
    summary: str
    language: str
    sentiment: Dict
    emotions: Dict
    key_topics: List[str]

class ContentEnrichmentPipeline:
    """Complete pipeline for content enrichment."""

    def __init__(
        self,
        openai_api_key: str,
        enable_categories: bool = True,
        enable_tags: bool = True,
        enable_summary: bool = True,
        enable_language: bool = True,
        enable_sentiment: bool = True,
        enable_emotions: bool = True
    ):
        # Initialize components
        self.llm_client = OpenAI(api_key=openai_api_key)

        if enable_categories:
            self.categorizer = ZeroShotCategorizer(openai_api_key)

        if enable_tags:
            self.keyword_tagger = KeywordTagger()
            self.llm_tagger = LLMTagger(openai_api_key)

        if enable_summary:
            self.summarizer = LLMSummarizer(openai_api_key)

        if enable_language:
            self.language_detector = LanguageDetector()

        if enable_sentiment:
            self.sentiment_analyzer = SentimentAnalyzer()

        if enable_emotions:
            self.emotion_analyzer = EmotionAnalyzer()

        self.enabled_features = {
            "categories": enable_categories,
            "tags": enable_tags,
            "summary": enable_summary,
            "language": enable_language,
            "sentiment": enable_sentiment,
            "emotions": enable_emotions
        }

    def enrich(
        self,
        text: str,
        category_options: Optional[List[str]] = None
    ) -> EnrichedContent:
        """
        Enrich content with all enabled features.

        Args:
            text: Content to enrich
            category_options: Optional list of category options

        Returns:
            EnrichedContent object with all metadata
        """
        print("Starting content enrichment...")

        # Language detection
        language = "en"
        if self.enabled_features["language"]:
            print("Detecting language...")
            lang_result = self.language_detector.detect_language(text)
            language = lang_result["language_code"]

        # Categorization
        categories = []
        if self.enabled_features["categories"] and category_options:
            print("Categorizing content...")
            cat_result = self.categorizer.categorize(
                text,
                category_options,
                multi_label=True
            )
            categories = cat_result["all_categories"]

        # Tag generation
        tags = []
        if self.enabled_features["tags"]:
            print("Generating tags...")
            # Combine keyword extraction and LLM tagging
            keyword_tags = self.keyword_tagger.extract_combined(text, top_n=5)
            llm_tags_result = self.llm_tagger.generate_tags(text, num_tags=5)
            llm_tags = llm_tags_result["tags"]

            # Combine and deduplicate
            tags = list(set(keyword_tags + llm_tags))[:10]

        # Summarization
        summary = ""
        if self.enabled_features["summary"]:
            print("Generating summary...")
            summary_result = self.summarizer.summarize(
                text,
                style="concise",
                length="medium"
            )
            summary = summary_result["summary"]

        # Sentiment analysis
        sentiment = {}
        if self.enabled_features["sentiment"]:
            print("Analyzing sentiment...")
            sentiment = self.sentiment_analyzer.analyze(text)

        # Emotion detection
        emotions = {}
        if self.enabled_features["emotions"]:
            print("Detecting emotions...")
            emotions = self.emotion_analyzer.analyze_emotions(text)

        # Extract key topics (from tags or summary)
        key_topics = tags[:3] if tags else []

        print("Enrichment complete!")

        return EnrichedContent(
            original_text=text,
            categories=categories,
            tags=tags,
            summary=summary,
            language=language,
            sentiment=sentiment,
            emotions=emotions,
            key_topics=key_topics
        )

    def enrich_batch(
        self,
        texts: List[str],
        category_options: Optional[List[str]] = None
    ) -> List[EnrichedContent]:
        """Enrich multiple documents."""
        return [
            self.enrich(text, category_options)
            for text in texts
        ]

    def to_dict(self, enriched: EnrichedContent) -> Dict:
        """Convert EnrichedContent to dictionary."""
        return {
            "original_text": enriched.original_text,
            "categories": enriched.categories,
            "tags": enriched.tags,
            "summary": enriched.summary,
            "language": enriched.language,
            "sentiment": enriched.sentiment,
            "emotions": enriched.emotions,
            "key_topics": enriched.key_topics
        }

# Usage example
pipeline = ContentEnrichmentPipeline(
    openai_api_key="sk-...",
    enable_categories=True,
    enable_tags=True,
    enable_summary=True,
    enable_language=True,
    enable_sentiment=True,
    enable_emotions=True
)

text = """
The latest developments in renewable energy are transforming the global energy landscape.
Solar and wind power are becoming increasingly cost-competitive with fossil fuels.
Major investments in battery storage technology are addressing intermittency challenges.
Governments worldwide are setting ambitious targets for carbon neutrality.
This transition represents both significant opportunities and challenges for industries
and economies around the world.
"""

categories = ["Technology", "Environment", "Business", "Politics", "Science"]

enriched = pipeline.enrich(text, category_options=categories)

print("\n=== Enrichment Results ===")
print(f"Categories: {enriched.categories}")
print(f"Tags: {enriched.tags}")
print(f"Summary: {enriched.summary}")
print(f"Language: {enriched.language}")
print(f"Sentiment: {enriched.sentiment['sentiment']} ({enriched.sentiment['confidence']:.2%})")
print(f"Dominant emotion: {enriched.emotions['dominant_emotion']}")
print(f"Key topics: {enriched.key_topics}")
```

### Async Pipeline for Scale

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

class AsyncEnrichmentPipeline:
    """Asynchronous content enrichment for high throughput."""

    def __init__(self, openai_api_key: str):
        self.sync_pipeline = ContentEnrichmentPipeline(openai_api_key)
        self.executor = ThreadPoolExecutor(max_workers=10)

    async def enrich_async(
        self,
        text: str,
        category_options: Optional[List[str]] = None
    ) -> EnrichedContent:
        """Enrich content asynchronously."""
        loop = asyncio.get_event_loop()
        return await loop.run_in_executor(
            self.executor,
            self.sync_pipeline.enrich,
            text,
            category_options
        )

    async def enrich_batch_async(
        self,
        texts: List[str],
        category_options: Optional[List[str]] = None
    ) -> List[EnrichedContent]:
        """Enrich multiple documents concurrently."""
        tasks = [
            self.enrich_async(text, category_options)
            for text in texts
        ]
        return await asyncio.gather(*tasks)

# Usage
async def main():
    pipeline = AsyncEnrichmentPipeline(openai_api_key="sk-...")

    texts = [
        "Article 1 content...",
        "Article 2 content...",
        "Article 3 content...",
        # ... many more
    ]

    categories = ["Technology", "Business", "Science"]

    results = await pipeline.enrich_batch_async(texts, categories)

    for i, result in enumerate(results):
        print(f"\nDocument {i+1}:")
        print(f"Categories: {result.categories}")
        print(f"Tags: {result.tags[:5]}")
        print(f"Summary: {result.summary[:100]}...")

asyncio.run(main())
```

## Best Practices

### 1. Performance Optimization

- **Batch Processing**: Process multiple documents together
- **Caching**: Cache API responses for repeated content
- **Async Operations**: Use async for parallel processing
- **Model Selection**: Balance accuracy vs. speed
- **Early Filtering**: Filter out low-quality content early

### 2. Cost Management

- **API Optimization**: Batch API calls when possible
- **Local Models**: Use open-source models for high-volume tasks
- **Smart Sampling**: Test on samples before full processing
- **Tiered Processing**: Use expensive models only when needed

### 3. Quality Assurance

- **Human Review**: Sample and review enriched content
- **Validation**: Validate generated metadata
- **Consistency**: Ensure consistent categorization
- **Fallbacks**: Handle errors gracefully
- **Monitoring**: Track enrichment quality metrics

### 4. Scalability

- **Distributed Processing**: Use message queues for large-scale enrichment
- **Database Integration**: Store enriched metadata efficiently
- **Incremental Updates**: Re-enrich only changed content
- **Resource Management**: Monitor memory and CPU usage

### 5. Privacy and Compliance

- **Data Handling**: Follow data protection regulations
- **API Terms**: Comply with API provider terms
- **Content Filtering**: Screen for inappropriate content
- **Audit Logs**: Maintain enrichment history

---

**Related Documentation:**
- [Semantic Search](./semantic-search.md) - Use enriched content for better search
- [Chat Integration](./chat-search.md) - Conversational interfaces for enriched content
