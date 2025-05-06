# 📚 Spotify Full-Text Search Wiki
Welcome to the technical documentation for the `spotify-full-text-search` project, a search engine clone that mimics Spotify’s search experience using Elasticsearch. This guide explains how the system works internally, with a focus on the search engine flow, architecture, and how data is processed and ranked.

---
## 🔍 What Is Elasticsearch?

Elasticsearch is a distributed search engine built on top of Apache Lucene. It powers full-text search features with high performance and scalability.

Key Highlights:

- Built on **Apache Lucene** for powerful full-text search capabilities.
- Organizes data and provides an index for them.
- Fast search (or near real-time search) through millions of items.
- Works on both structured and unstructured data.
- Finds matches quickly, even with typos or similar words.
- Distributed system that **scales horizontally** by adding nodes to handle more data/queries.

> Full-text search finds the best matches in huge datasets, like searching for songs on Spotify, unlike exact matches in traditional databases.

---

## 🧭 How a Query Becomes a Result
```
Query → Stemming/Synonyms → Scoring → Boosting → Result
```

### ✅ Stemming
This process reduces words to their root form. For example, a user searching for "dancing" will also match results like "dance party" or "dance hits", because both "dancing" and "dance" share the same root.

### 🔁 Synonym Matching
Elasticsearch can define equivalence between terms.  
For Spotify, `hip hop` and `rap` might be treated as synonyms, ensuring users find relevant content regardless of terminology.

### 📈 Similarity Scores
Each document receives a **relevance score** based on how well it matches the query using the **TF-IDF** algorithm (Term Frequency–Inverse Document Frequency).

These scores determine result ordering and help present the most relevant content first.

### 🎯 Result Prioritization
Beyond text relevance, Elasticsearch allows **boosting** certain fields or document types.

Spotify might prioritize **official albums over podcasts** when a user searches for an artist name.

---

## 🆚 SQL vs Elasticsearch

| RDBMS         | Elasticsearch  |
|---------------|----------------|
| Table         | Index          |
| Row           | Document       |
| Column        | Field          |

### Comparison with SQL:
- SQL searches are **slow for big data** and don’t rank results like searching for a book by exact title only.
- Elasticsearch **finds and ranks matches fast**, like searching `happy songs` on Spotify.

> Traditional databases use rigid tables, like a spreadsheet for songs.  
> **Elasticsearch uses flexible JSON documents**, like digital cards for each song — perfect for varied data like lyrics or playlists.

---


