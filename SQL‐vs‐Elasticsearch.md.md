# SQL vs Elasticsearch

| Concept        | SQL (RDBMS) | Elasticsearch     |
|----------------|-------------|-------------------|
| Data Container | Table       | Index             |
| Record         | Row         | Document          |
| Attribute      | Column      | Field             |

## Key Differences:

- SQL is rigid and optimized for exact matches.
- Elasticsearch is flexible and ideal for full-text and fuzzy matches.
- SQL uses structured schemas; Elasticsearch uses JSON documents.

### Example:
- SQL: search for exact book title
- Elasticsearch: search for "happy songs" → finds related and fuzzy matches too
